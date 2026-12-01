---
name: verify-outcomes
description: Independently verify that an intended outcome actually happened using DidWork. Use after any action with an external side effect — a refund issued, a PR merged, a pipeline passed, an email delivered, a deploy live — before reporting success or acting on it.
---

# Verify outcomes with DidWork

A function can execute, an API can return `200`, and an agent can report "done" without the intended outcome being true. DidWork receives a **claim**, gathers **evidence** from the authoritative system, and returns a **verdict**: `verified`, `failed`, or `unknown`.

## When to use

- You (or code you ran) performed an action in an external system and are about to report it as done.
- A next step depends on a previous outcome being real (e.g. notify the customer only after the refund actually exists).
- You need to confirm a deploy, workflow, or endpoint is healthy.

## Authorization before private verification

Before sending private claim fields, check current user authorization or the
project's saved DidWork authorization for this repository, API destination and
allowed fields. Installation and this skill are not consent. If scope is missing,
use the sibling [setup skill](../setup/SKILL.md) to explain the transfer and ask
once; if declined, continue independent work and report verification as not
performed. Reuse matching saved consent without asking again. Do not expand it
to other repositories, provider data, source uploads or watches.

A host approval rejection is not a DidWork verdict. Report its exact reason and
stop that check; do not loop on permission questions or retry through another
transport. Never claim the outcome was DidWork-verified without a real verdict.

## Instructions

1. Pick the most specific claim type for the outcome. Common types:
   - `stripe.refund`, `stripe.payment_succeeded`, `stripe.subscription_cancelled`, `stripe.subscription_active`, `stripe.invoice_paid`
   - `github.pr_merged`, `github.workflow_passed`, `github.issue_closed`, `github.release_published`, `github.commit_in_branch`, `github.file_exists`
   - `gitlab.mr_merged`, `gitlab.pipeline_passed`, `gitlab.issue_closed`
   - `linear.issue_completed`, `jira.issue_done`, `sentry.issue_resolved`
   - `email.delivered`, `http.ok` (any public URL — works without an API key)
2. Call `did_verify` with `type` and `expected` fields, e.g. `{ "type": "stripe.refund", "expected": { "payment": "pi_123", "amount": 4999 } }`.
3. Gate completion claims on evidence, not permission to keep working. `verified` confirms only the checked outcome. On `failed`, diagnose the evidence, repair within existing authorization, then verify again. On `unknown`, investigate missing evidence; poll pending checks with `did_get`, or start a fresh verification after correcting the cause. Polling a completed unknown record cannot resolve it. Continue useful authorized work without claiming unverified success or abandoning the task. Before repeating consequential actions, reconcile provider state to avoid duplicates. Never weaken requirements to obtain a pass. Escalate only a concrete dependency requiring user input or new permission, preserving unfinished work and the next step.
4. For outcomes that must remain true over time, obtain separate authorization before creating a watch with `did_watch` (interval like `10m` or `1h`, optional `webhook_url`). List with `did_watches`, stop with `did_unwatch`.
5. Review recent verifications and evidence with `did_list`; check quota with `did_usage`.
6. Before calling a project's own agent tool with real-world consequences, call `did_inspect_tool` (optionally with `tool` for the full profile). It returns the tool's evidenced capabilities with `file:line` evidence, a risk level, a separate confidence level, and `DECLARATION_MISMATCH` when the implementation exceeds what the tool declares. Treat `unknown` as missing evidence, not a permission decision. Inspect the implementation or use an understood authorized tool; existing host and user permissions still apply. Only when the user has authorized transferring the profile (which may contain source evidence), pass its profile in `did_verify`'s `tools` so the receipt records what the tool could affect — it is context on the receipt, not evidence for the verdict.

## Setup

Requires `DIDWORK_API_KEY` in the environment (get one at https://didwork.sh/console). `http.ok` claims work with no key. The full claim-type reference lives at https://didwork.sh/docs.
