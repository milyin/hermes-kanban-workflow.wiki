An operator installs the workflow beside a project. Hermes owns the board and the process that claims work. The project owns what is worth doing, where results belong and who may release them. The distinction matters: an accepted card can describe a draft that has not merged.

Contents: [Actors, records and ownership](#actors-records-and-ownership) · [Boundaries](#boundaries) · [Installation and upgrades](#installation-and-upgrades) · [Reading the dashboard](#reading-the-dashboard) · [Scheduling](#scheduling) · [Intake and independent review](#intake-and-independent-review) · [How links survive a handoff](#how-links-survive-a-handoff) · [Worker sessions](#worker-sessions) · [Publication and release](#publication-and-release)

## Actors, records and ownership

The operator selects project policy; a repository approver authorizes release. They may be the same person, but configuring a destination is not approving a change. Planning owns the issue specification. Reconciliation translates it into a card; the Hermes gateway owns claims. Developer and Reviewer are assigned Hermes profiles, not model products. Each delegates its turn to a named worker (Codex or Copilot) and validates the result. The release role consumes reviewed evidence rather than producing it.

The ownership map below separates the durable records from the components that act on them. A named link identifies a destination; it grants no access. A reviewed head is the exact commit accepted in review, not a branch name.

```mermaid
flowchart LR
  Operator -->|configures| Policy[Project workflow checkout]
  Planning -->|specifies work in| Issue[Issue or PR]
  Reconciliation -->|reads| Issue
  Reconciliation -->|sets links and prerequisites on| Card[Native board card]
  Card -->|links to| Issue
  Gateway -->|claims and routes| Card
  Policy -->|sets assignments and repository rules for| Roles[Workflow roles]
  Roles -->|record verified heads on| Card
  Planning -->|commits model facts to| Policy
```

The handoff has two decision points: the gateway can finish independent review without permission to merge, and a release cannot reuse review of a different head.

```mermaid
sequenceDiagram
  participant G as Hermes gateway
  participant D as Developer profile
  participant W as Developer worker
  participant R as Reviewer profile
  participant V as Reviewer worker
  participant L as Release role
  participant F as Repository host
  G->>D: Claim ready card
  D->>W: Pass named links and task
  W->>F: Publish tested draft
  W-->>D: Return result with null or complete links
  D->>D: Validate result before recording a candidate
  D-->>G: Hand off verified head
  G->>R: Dispatch independent review
  R->>V: Check linked draft in separate workspace
  V-->>R: Return verdict with null or complete links
  R->>R: Validate result and recheck heads for approval
  R-->>G: Request changes or accept exact head
  L->>F: Check accepted head, human approval and release gates
```

## Boundaries

Keep three records. The board records assignments, prerequisites, holds, run ownership and named links. The issue or PR records the task, acceptance criteria, findings and deliverable. A versioned project workflow records cross-task policy and named facts that a newly started profile must know. Scratch is a place to work, not a fourth durable record. A read-only investigation can finish with an issue comment; not every card needs a checkout or PR.

The shared workflow interprets links and supplies role instructions. Repository adapters handle checkout, PR inspection, identity and release. A project can select its own reporting destination: this Wiki is policy for this deployment, not a requirement for every card. [The operator's goal](https://github.com/milyin/hermes-kanban-workflow/issues/108) is to separate card administration from Git and core instructions from GitHub. Today you can replace the instructions for reading issues. The workflow still checks for GitHub URLs before it submits a new card to Hermes. Changing an intake prompt alone cannot add another repository host.

## Installation and upgrades

Bootstrap into a project directory rather than the user's global home. Keep the shared source, installed code, profile runtime and board under `.hermes-local/`; keep project policy in a separate Git checkout, `.hermes-kanban-project-workflow/`. Seed missing role prompts without overwriting existing ones. Give each installation a project branch so prompt edits and memory updates can be synchronized without overwriting a sibling deployment. Load the committed project prompt, facts and open escalations on each role run. A local-only policy repository retains that history without a remote.

Resolve the board slug and default review assignment from board policy. Resolve source, destination, base, final branch, required checks and approvers per repository. Keep host secrets out of both repositories. Select the Hermes profile model separately from the named worker model. Verify the setup in layers: `install.sh check` and board readback establish local readiness; an actual model turn establishes inference readiness; a separately authorized write establishes repository access. None implies the next.

Field Service can capture local edits to managed shared code upstream as a draft, or merge upstream changes downstream. Both directions are opt-in. Preserve local project policy; if overlapping edits cannot be reconciled, keep the active installation and open a decision instead of deploying a partial merge. Setup and upgrade consent are distinct: reconcile only declared exact commands, preserve operator-owned rules and revocations, and report missing host prerequisites. An allowlist does not grant remote permission. Uninstall suspends dispatch and scheduled entry points, removing owned launchers rather than deleting the board, policy history or unrelated files. Reinstall can restore the retained setup.

To register the first code target, add `repositories: {example/service: {base_branch: main}}` to `repositories.yaml` in the bound project workflow checkout, substituting the actual destination and branch. Commit it for deployment history. The [policy reader](https://github.com/milyin/hermes-kanban-workflow/blob/f89f820/scripts/project_policy.py) uses the current file, not a cached release snapshot. The clone source defaults to the destination and the final branch to the base. No binding or no file means no configured targets; a bound checkout that disappeared is an error. Read back the target before testing credentials. Neither an empty board nor a valid entry proves that anyone can publish.

## Reading the dashboard

Open the isolated dashboard on loopback or through the configured tunnel. Kanban shows individual cards. The [Workflow tab](https://github.com/milyin/hermes-kanban-workflow/issues/109) beside it shows this installation's defaults. Use it to answer “Who gets a new card?” or “Which files supply the intake instructions?” It cannot edit a setting, tell you who claimed a particular card or show the exact text of a past run.

```mermaid
flowchart LR
  Tab[Workflow tab] -->|requests settings| API[Dashboard plugin]
  API -->|runs local helper| Resolver[Workflow settings reader]
  Resolver -->|reads assignments and paths| Files[Installed code and project files]
  Resolver -->|reads profile prompts at HEAD| History[Project Git history]
  Resolver -->|returns metadata| API
  API -->|sends uncached response| Tab
```

The [plugin](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/dashboard/dashboard/plugin_api.py) locates the installation from its own file path. The browser cannot select a different project. The plugin runs that installation's Python with only the search path in its environment. It returns paths and assignments rather than prompt bodies or logs. An uninstall marker produces HTTP 404. If the helper fails or times out, the plugin returns 503 rather than guessing defaults.

The [settings reader](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/dashboard_settings.py) uses the same schedule and worker settings readers as the runners. “Project prompt commit” applies to profile `prompt.md` files. It does **not** freeze the whole configuration. For example, edit a project `cron.yaml` and add a prompt to `developer/worker.yaml` without committing. On reload, the schedule and worker prompt paths can change while the displayed commit stays the same. An uncommitted `developer/prompt.md` won't replace the committed guidance. When diagnosing a mismatch, compare the working files as well as that commit.

## Scheduling

Use one gateway dispatcher for eligible work and independent review; turn automatic decomposition off. Do not have a second scheduler claim the same cards. A schedule proxy wakes every five minutes for periodic responsibilities. Merge system and project schedules by job and element name; a project may replace the profile, prompt list, mode or cadence. Resolve timezone and record claimed slots so a duplicate tick does not launch a duplicate pass. Serialize overlapping passes by profile: skip overlap, but report a genuine role failure.

In the [shipped schedule](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/cron.yaml), the strategic pass starts at 03:05 with planning followed by profile memory review. Tactical reconciliation runs at minute five every six hours; the Coordinator is its default assignment. Operational exception handling runs every ten minutes. These are defaults, not hard-coded responsibilities of profiles with those names. Run the proxy with `--check` to inspect the effective schedule without starting agents.

`./setup.sh cron show` prints the project override if one exists, otherwise the system file. For example, if it prints only `jobs: {operational: {enabled: false}}`, the project has paused operational work. Planning and reconciliation still inherit their schedules. To see the combined result, open Workflow or use the proxy check. Take care with an empty mapping: omitting `jobs` keeps inherited jobs, but `jobs: {}` removes them all. [The editor](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/scripts/project_setup.py#L65-L97) validates a temporary copy against the real project before saving. If someone else saves first, reopen the file rather than overwriting their change.

The schedule check tells you who will run, not what text they will receive or whether they ran. For `tactical / cards`, the [resolver](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/proxy_cron.py) puts `cron-prompts/cards.md` first. The next file, [the GitHub issue source](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/cron-prompts/issue-sources/github.md), selects `gh`, HTTPS checkout and the configured App. In project `cron.yaml`, use `integration_prompts` to replace only that second part. `append_prompts` adds instructions last. Setting `prompts` discards the entire inherited list, including its integration. Check the order in Workflow. All three choices can still print `cards=coordinator`. If the source is unavailable, reconciliation must stop before changing the queue.

When a pass seems to be missing, distinguish a scheduled time slot from a successful run. The [proxy](https://github.com/milyin/hermes-kanban-workflow/blob/f89f820/workflow/code/proxy_cron.py#L272-L297) saves the latest due slot under the job name before starting its elements. On first startup it records a slot older than or equal to one polling interval without running it. If one element later reports an error, the proxy reports failure and still tries the remaining elements. A second tick for that slot does not retry the failed element. This prevents duplicate launches; the saved slot alone cannot tell an operator that planning finished.

## Intake and independent review

Planning verifies the issue against live evidence and records scope, deliverable, acceptance checks, priority and predecessors there. Reconciliation compares it with existing cards, uses a stable lowercased repository-and-issue key for retries, maps real prerequisites to native parent edges and leaves ambiguous dependencies out of Ready. The card needs a short purpose and typed Markdown bullets under `## Worker links` (Repository, Issue, Pull request or Wiki page). The adapter extracts the links; board chatter is not the worker's specification. Triage and explicit holds do not become runnable just because there is capacity.

When dependencies clear, the gateway claims a ready card for its assigned Developer. That profile calls the named worker and validates its structured response, rather than doing the task itself. A `ready` response hands off durable links and verified candidate heads. Invalid results or missing prerequisites do not count as completion. For a newly reported draft, bind the remote URL, branch and head to the clean tested checkout. On caller timeout do not assume the worker quit: retain its claim until settlement and recheck any late verified receipt against the live head on recovery.

The Reviewer profile calls its own worker with current links, a separate session and review checkout. Check candidate heads before and after review. `changes_requested` sends actionable findings to the linked source and returns the card to its recorded Developer; `approved` records reviewed heads and completes native review. A changed head requires fresh evidence. Keep the board contract local-only: independent review accepts the card, while repository policy controls release.

## How links survive a handoff

Suppose a card names issue 7 and the Developer opens draft 8. The Reviewer needs both the acceptance criteria and the draft. The card can start with one typed bullet under `## Worker links`:

```markdown
- Issue: [scope](https://github.com/team/example/issues/7)
```

The [intake command](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/roles.py#L196-L216) checks the description before creating a card. The [link parser](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/worker_contract.py) expects exactly one such section. It ignores URLs elsewhere, checks each destination against its type, lowercases owner and repository, and removes duplicates within a type. The launcher passes the resulting lists to the named worker, not the rest of the description. The labels help readers; the URLs identify the work.

The card can omit unused bullet types. A worker returning JSON has a different choice: `links: null` keeps the original lists, or a complete object replaces them. To add draft 8 and keep issue 7, the Developer returns:

```json
{
  "status": "ready",
  "links": {
    "repositories": [],
    "issues": ["https://github.com/team/example/issues/7"],
    "pull_requests": ["https://github.com/team/example/pull/8"],
    "wiki_pages": []
  },
  "reason": null
}
```

Both profiles use the [same parser](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/workflow/worker_contract.py#L43-L67). The four arrays must contain at least one valid URL between them. Omitting `issues` now blocks the handoff before the launcher records a new candidate or changes the card links. Returning `issues: []` explicitly removes the issue, so include every link the next worker needs. A blocked worker must supply a nonblank reason and `links: null`. [PR #116](https://github.com/milyin/hermes-kanban-workflow/pull/116) fixed [#115](https://github.com/milyin/hermes-kanban-workflow/issues/115); it didn't change the bullet format.

The [handoff writer](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/worker.py#L199-L214) locks the board for a write, checks the active run and assignee, and reads the card again. If someone changed the destinations in the meantime, the writer stops rather than replacing their scope. Otherwise it preserves surrounding notes, removes matching legacy PR bullets for verified drafts and records an edit if the body changed. A link identifies draft 8. The separate review receipt records which commit the Reviewer accepted.

## Worker sessions

The profile determines whose settings to read. The job determines which instructions to give the worker. For example, `./setup.sh worker reviewer --agent copilot` changes the Reviewer preset, leaving Developer alone. [Setup](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/scripts/project_setup.py#L28-L47) drops the previous agent's model override on a switch and keeps the project prompt. Without an explicit model, [the resolver](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/scripts/worker_settings.py#L41-L49) chooses `auto` for Copilot or the installation default for Codex. `--default-model` clears an override without switching agents.

```mermaid
flowchart TD
  Setup[Project setup] -->|saves selection| Preset[Profile worker.yaml]
  Gateway[Hermes gateway] -->|dispatches assigned profile| Launcher[Worker launcher]
  Launcher -->|reads on each turn| Preset
  Launcher -->|opens or resumes thread| Codex[Codex app server]
  Launcher -->|starts isolated process| Copilot[Copilot CLI]
  Policy[Administrator policy] -->|requires sandbox| Copilot
  Codex -->|returns result| Parser[Shared result parser]
  Copilot -->|returns result| Parser
  Parser -->|passes valid result to| Handoff[Profile handoff]
```

Run `./setup.sh worker reviewer` to read back the choice. Even a successful `copilot` / `auto` readback says nothing about login. At dispatch, the [launcher](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/workflow/worker.py#L144-L196) combines common instructions, the Developer or Reviewer instructions, the optional profile prompt and the current named links. It passes the selected worker a scratch workspace and a result schema. The profile saves the run result before scratch cleanup.

Codex is the default. Start an app-server thread on first dispatch or resume the worker's saved thread for the board/card/profile. Record its ID and working directory; advertise a live socket while the thread accepts connections. `./session.sh WORKER CARD_ID` reads user and assistant messages from persisted rollout history and follows live output, without sending a turn or acquiring control. Multiple viewers can coexist. `--board BOARD` selects another board. `--take` instead obtains exclusive control: attach to the live endpoint or resume the saved thread. If the scratch checkout is gone, use a separate operator workspace, not a reconstruction of uncommitted files. After intervention in an active run, wait for disconnect and idle, discard the automated verdict and park for operator routing. Record agreed scope in the issue or PR before returning the card to Ready.

Copilot starts a fresh noninteractive process in an empty launch directory with a temporary private home. An interactive login in the operator's home does not follow it. The [adapter](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/workflow/copilot_runner.py) needs a separate model credential in the launcher's environment. The GitHub App authorizes repository operations, not model calls. The adapter checks the CLI and Linux sandbox in that environment and requires an administrator policy that forbids bypass. A successful host check can coexist with a failed check inside a worker. Only an authenticated turn through the assigned gateway demonstrates that the setup works. [Draft #118](https://github.com/milyin/hermes-kanban-workflow/pull/118) proposes checking prerequisites before saving a preset.

For Copilot, the session command uses the recorded run ID to show the completed response. There is no live transcript or thread to resume, and `--take` is rejected. Both workers still follow the same result and independent review rules. See the [session launcher](https://github.com/milyin/hermes-kanban-workflow/blob/6e5d567/workflow/worker.py#L524-L550).

## Publication and release

Publish durable evidence before surrendering scratch. For code, push the tested branch, create or update its draft and describe verification. Check publication by reading back the exact PR. Use the deployment App where configured; host-scheduled Field Service publication is a [known identity gap](https://github.com/milyin/hermes-kanban-workflow/issues/101), not proof of universal App isolation. For stacked work record the intended branch, base and predecessor in the linked source. Verify the predecessor revision; after it merges, integrate the final base, retarget the existing draft and review the new head.

After board acceptance, the release role checks the accepted head and base before marking a draft ready. Managed merge also needs target authorization, human approval of that exact head, mergeability and required checks. A failed gate leaves the PR unmerged. Verify delivery before archival. Planning consumes a separately keyed merge receipt only after checking the PR against the intended final branch and live code. Commit the receipt with the model change or the reason none is needed. Historical archived review evidence can recover a missed notification; it does not authorize a new release. These separations let a retry recover evidence without repeating a write or treating an old approval as authority over new code.
