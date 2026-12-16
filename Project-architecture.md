An operator installs the workflow beside a project. Hermes owns the board and the process that claims work. The project decides what is worth doing, where results belong and who may release them. An accepted card can describe a draft that has not merged.

Contents: [Actors, records and ownership](#actors-records-and-ownership) · [Boundaries](#boundaries) · [Concurrent memory edits](#concurrent-memory-edits) · [Installation and upgrades](#installation-and-upgrades) · [Field Service recovery](#field-service-recovery) · [Reading the dashboard](#reading-the-dashboard) · [Scheduling](#scheduling) · [Intake and independent review](#intake-and-independent-review) · [How links survive a handoff](#how-links-survive-a-handoff) · [Worker sessions](#worker-sessions) · [Publication and release](#publication-and-release) · [Which checks count](#which-checks-count)

## Actors, records and ownership

The operator selects project policy. A repository approver authorizes release. They may be the same person, but configuring a destination is not approving a change. Planning owns the issue specification. Reconciliation translates it into a card. The Hermes gateway claims eligible work. Developer and Reviewer are assigned Hermes profiles, not model products. Each delegates its turn to a named worker (Codex or Copilot) and validates the result. The release role checks the resulting evidence. Field Service maintains the installation and can propose shared changes upstream.

The ownership map separates durable records from the components that act on them. A named link identifies a destination; it grants no access. A reviewed head is the exact commit accepted in review, not a branch name.

```mermaid
flowchart LR
  Operator -->|configures| Policy[Project workflow checkout]
  Planning -->|specifies work in| Issue[Issue or PR]
  Reconciliation -->|reads| Issue
  Reconciliation -->|sets links and prerequisites on| Card[Native board card]
  Card -->|links to| Issue
  Gateway -->|claims and routes| Card
  Policy -->|sets assignments and repository rules for| Roles[Workflow roles]
  Roles -->|read back reports from| Issue
  Roles -->|record evidence references and heads on| Card
  Planning -->|commits model facts to| Policy
  Service[Field Service] -->|syncs| Policy
  Service -->|records maintenance conflicts on| Page[Field Service profile page]
  Operator -->|reviews proposed resolution on| Page
  Service -->|proposes shared changes through| App[GitHub App]
```

The gateway can finish independent review without permission to merge. The release role cannot reuse review of a different head. This diagram follows a successful delivery, including a possible correction to the worker's response.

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
  D->>W: Pass instructions and named links
  W->>F: Read task and acceptance checks
  W->>F: Publish tested draft
  W-->>D: Return result
  opt Malformed result
    D->>W: Request corrected JSON in the same session
    W-->>D: Return corrected result
  end
  D->>D: Validate result and verify candidate
  D-->>G: Hand off verified head
  G->>R: Dispatch independent review
  R->>V: Check linked draft in separate workspace
  V->>F: Post signed report on each reviewed PR
  V-->>R: Return verdict with unchanged links
  R->>F: Read back reports and compare head, base branch and PR base commit
  R-->>G: Request changes or accept exact head
  L->>F: Check accepted head, human approval and release gates
```

## Boundaries

The board records assignments, prerequisites, holds, run ownership and named links. The issue or PR records the task, acceptance criteria, findings and deliverable. A versioned project workflow records cross-task policy and named facts that a newly started profile must know. Scratch is a place to work, not a fourth durable record. A read-only investigation can finish with an issue comment; not every card needs a checkout or PR.

The shared workflow interprets links and supplies role instructions. Repository adapters handle checkout, PR inspection, identity and release. A project can select its own reporting destination: this Wiki is policy for this deployment. [The operator's goal](https://github.com/milyin/hermes-kanban-workflow/issues/108) is to separate card administration from Git and core instructions from GitHub. Today you can replace the instructions for reading issues. The workflow still checks for GitHub URLs before submitting a card to Hermes. Changing an intake prompt alone cannot add another repository host.

## Concurrent memory edits

Suppose planning reads the project checkout, then the Coordinator saves a board checkpoint. Planning can still record a verified merge. Each profile owns its own named files, and [the memory writer](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/workprompts.py#L319-L352) compares the entries it would update. The revision read must be an ancestor of the current commit. An identical replay needs no new commit.

Now suppose a second planner changed the very fact the first planner is updating. If a write is needed and any requested entry changed, the writer refuses the whole edit. The merge receipt stays pending. Read the new fact, reconcile the evidence and submit both names together. A [prompt replacement](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/workprompts.py#L268-L282) has a stricter rule: reload after any change of the expected commit.

Both paths lock edits and check for local changes to the target files. The [Git transaction](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/workprompts.py#L188-L234) builds a commit in a temporary index, so a maintainer's unrelated staged work stays out. Git checks the old branch tip again before updating the files. A separate synchronization step follows a memory edit. Check the local commit before retrying a failed push.

## Installation and upgrades

For fresh unattended setup, give [bootstrap](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/bootstrap.sh) `--non-interactive --parent DIRECTORY --workflow-repo ''` for local Git, or name the project's policy repository instead of the empty string. The directory and repository choice must be explicit on a fresh install. A repeat can reuse the binding. “Project initialized” leaves Hermes and Codex model readiness [unverified](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/install.py#L535-L536).

Keep the shared source, installed code, profile runtime and board under `.hermes-local/`. Keep project policy in a separate Git checkout, `.hermes-kanban-project-workflow/`. Seed missing role prompts without overwriting existing ones. Give each installation a project branch so prompt edits and memory updates can be synchronized without overwriting a sibling deployment. Load the committed project prompt, facts and open escalations on each role run. A local-only policy repository retains that history without a remote.

Resolve the board slug and default review assignment from board policy. Resolve source, destination, base, final branch, required checks and approvers per repository. Keep host secrets out of both repositories. Select the Hermes profile model separately from the named worker model. Verify the setup in layers: `install.sh check` and board readback establish local readiness; an actual model turn establishes inference readiness; a separately authorized write establishes repository access. Sign in to Hermes and Codex separately.

To register the first code target, add `repositories: {example/service: {base_branch: main}}` to `repositories.yaml` in the bound project workflow checkout, substituting the actual destination and branch. Commit it for deployment history. The [policy reader](https://github.com/milyin/hermes-kanban-workflow/blob/f89f820/scripts/project_policy.py) uses the current file. The clone source defaults to the destination and the final branch to the base. No binding or no file means no configured targets. A bound checkout that disappeared is an error. Read back the target before testing credentials.

Setup and upgrade consent are distinct: reconcile only declared exact commands, preserve operator-owned rules and revocations, and report missing host prerequisites. An allowlist does not grant remote permission. Uninstall suspends dispatch and scheduled entry points, removing owned launchers rather than deleting the board, policy history or unrelated files. Reinstall can restore the retained setup.

### What survives interrupted setup

Suppose you choose a Codex Developer and a Copilot Reviewer. Setup can finish with the old workers still active. An unfinished installation and a deferred change to worker presets have separate records. A preset tells a profile which external program and model to use.

```mermaid
flowchart TD
  Start[Choose policy checkout] -->|local Git or permit remote sync| Runtime[Prepare runtime]
  Runtime -->|validate shared policy| Valid{Valid?}
  Valid -->|No| Stop[Repair before new binding or branch sync]
  Valid -->|Yes| Bind[Bind checkout and prepare installation branch]
  Bind -->|configure services and board| Models[Review profile and worker defaults]
  Models -->|no Copilot changes| Apply[Apply selected presets]
  Models -->|propose Copilot| Check{Managed check passes?}
  Check -->|Yes| Apply
  Check -->|repair and recheck| Check
  Check -->|guided deferral| Save[Save group locally and keep active presets]
  Check -->|unattended failure| Retry[Stop and print resume command]
  Apply -->|refresh| Finish[Finish init and clear installation marker]
  Save -->|refresh with current presets| Finish
```

Guided setup [shows the policy repository and branches](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L895-L943) before asking to publish. Enter declines remote sync. A local clone can remain. Bootstrap uses existing Git access. Later, GitHub decides the App's grants. [For ordinary commands](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/github_app.py#L295-L333), a repository selects its installation. Without a repository, an explicit installation ID wins, otherwise the lowest active ID wins. `repositories.yaml` still defines project targets.

Watch the [stage names](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install_progress.py#L52-L75). `--verbose` summarizes child activity without printing raw output. [Bad input](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install_ui.py#L49-L89), including undecodable terminal bytes, brings back the same question. End of input or Ctrl+C cancels. [Resume instructions](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L1129-L1193) use the retained installer, with validated repository options before binding and the existing checkout afterward. An unfinished fresh install blocks check and update. Saved maintenance settings and App setup can survive interruption.

Both workers use `codex-sandbox.yaml`. [Setup validates it](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L727-L756) before a new binding or branch sync. For a project that needs no outbound access, `network: {enabled: false, direct: false, domains: {}}` disables it. The [original incident](https://github.com/milyin/hermes-kanban-workflow/issues/172) predates these checks. A later worker failure need not undo an earlier branch push.

The [model summary](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L589-L642) separates Hermes providers from CLI sign-ins. Keep the proposed settings or customize new ones. A new Copilot worker defaults to sandboxed mode. Guided host mode runs tools with the gateway user's permissions and requires a protected deployment policy selector. The administrator supplies the policy.

If the managed check fails, repair it and recheck, or [defer the whole group](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L645-L713), including the Codex change. Unattended setup stops instead. On the next `init`, omit `--copilot-worker` when resuming deferred choices. The [writer](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/project_setup.py#L74-L130) compares file fingerprints so it won't overwrite a conflicting edit. It checks every distinct Copilot configuration before writing individual presets. [Finishing init](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/install.py#L1032-L1094) clears the installation marker even if the group is still deferred. Read back the active presets before dispatch.

## Field Service recovery

[The operator assigns maintenance to Field Service](https://github.com/milyin/hermes-kanban-workflow/issues/144#issuecomment-7682609533). A conflict in an application PR goes to its implementer. A conflict updating the workflow itself belongs on the Field Service profile page. Do not create a project card for it. Older installations can still produce such cards until upgraded.

```mermaid
flowchart TD
  Source[Installed source and runtime edits] -->|save snapshot| Stage[Disposable staging checkout]
  Upstream[Current upstream] -->|pin starting commit| Stage
  Stage -->|replay local edits for installation| Check{Local behavior verified?}
  Stage -->|conflict| Incident[Field Service incident]
  Check -->|Missing or failed| Incident
  Incident -->|adapt and verify against saved inputs| Stage
  Check -->|Yes| Inputs{Inputs and permissions still match?}
  Inputs -->|No| Stop[Refresh preview]
  Inputs -->|Downstream enabled| Refresh[Refresh runtime and verify installed revision]
  Stage -->|separate authorized publication of shareable changes| Draft[Verify App draft head]
```

The diagram follows an update with local edits. [Field Service](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/template_update.py#L314-L384) saves the installed source and the runtime edits since the last capture. It combines those edits with local commits, then replays the difference from their common base onto a clean copy of current upstream. This keeps private installation history out of the new upstream-based changes.

Suppose a local hook imports a function that upstream removed in another file. Git can apply the hook cleanly, yet the import fails. Before installing local changes, the updater requires the operator's `field-service-verify` executable to test the staged behavior and leave the checkout clean. A conflict or missing or failed check creates an [incident](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/field_service_conflicts.py) without replacing the installation. Failure output stays in a private local log. For a text conflict use **Prepare with Field Service** for a tool-free proposal. For a change across files, [prepare a separate checkout](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/doc/PROJECT.md#prepare-a-verified-reconciliation) at the incident's upstream commit. Once authorized, use `./update.sh --reconcile-from CHECKOUT` to verify the committed repair again.

The two directions are independent opt-ins. The [dashboard](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/code/dashboard_field_service.py#L195-L238) locks maintenance and checks the confirmed preview again. Pull rechecks the upstream tip, source, captured files, checkpoints and permissions before switching. If the [runtime refresh](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/template_update.py#L644-L698) fails after the switch, the pending revision remains for retry. Check the installed revision rather than trusting the source branch alone. Push does not install. It [excludes pinned files and installation ancestry](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/template_update.py#L410-L436). An empty difference creates no draft. The [earlier confirmation flow](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/dashboard_field_service.py#L189-L224) predates upstream staging.

A squash can preserve every reviewed file yet lose the ancestry Git needs for a clean merge. The [manual preparation command](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/prepare_field_service_reconciliation.py) handles this narrower case. It checks the merged PR, exact reviewed head, landing and independent approval by an account with at least Write access. It requires a direct conflict with the landing and a clean merge of the installed snapshot with the reviewed head that gives exactly the landed tree. The candidate joins the installed commit and squash landing as parents. Merging it with today's upstream tip must leave that tip's tree unchanged. The operator [runbook](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/doc/PROJECT.md#prepare-a-candidate-after-a-squash-landing) requires independent review and separate authorization to apply the bundle. Neither a scheduled update nor the page runs this command automatically.

## Reading the dashboard

Open the isolated dashboard on loopback or through the configured tunnel. [Settings](https://github.com/milyin/hermes-kanban-workflow/issues/109) began as an inventory. The [expanded Workflow tab](https://github.com/milyin/hermes-kanban-workflow/issues/138) separates project settings, Cron, Profiles and [Cards](https://github.com/milyin/hermes-kanban-workflow/pull/122). Choose the narrowest change: use Cards for a single retry, Profiles for a worker default and Cron for when a role runs.

```mermaid
flowchart LR
  Tab[Workflow tab] -->|sends operator token| API[Dashboard plugin]
  API -->|checks versions before edits| Resolver[Settings helper]
  API -->|edits schedules or runs one element| Cron[Cron helper]
  API -->|reads reports and logs| Turns[Profile history]
  API -->|runs tool-free prompt| Profile[Hermes profile]
  Resolver -->|reads assignments and paths| Files[Installed code and project files]
  Resolver -->|reads profile prompts at HEAD| History[Project Git history]
  API -->|sends uncached response| Tab
  Tab -->|requests card action| API
  API -->|checks operator token then calls| Cards[Card helper]
  Cards -->|compares and saves| Overrides[Per-card role settings]
  Cards -->|checks lane and requests relaunch| Board[Configured board]
```

The [plugin](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/dashboard/dashboard/plugin_api.py) locates the installation from its file path and requires operator authentication. The browser cannot select another project. Helpers receive a limited environment. An uninstall marker produces HTTP 404. An unavailable helper can return 503. Settings shows the source, effective or redacted value and manual steps for settings that require host access.

The [settings helper](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/dashboard_settings.py) saves review routing and worker configuration in working files. Replacing a project `prompt.md` creates a local commit. A profile's SOUL is its installation-local guidance. Dashboard edits to it stay out of shared updates. The profile model runs Hermes; the worker preset selects the agent that handles a card. A [manual profile prompt](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/dashboard_profiles.py#L30-L69) has no tools and cannot claim work or deliver a verdict.

Profiles groups [turn history](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/dashboard_history.py) by date and adds hours for frequent schedules. Open the report and event log for the same turn. The report gives the outcome, the log gives lifecycle times. A schedule reservation only identifies the request. The [history writer](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/profile_history.py) assigns a separate turn ID and keeps the first settled outcome. A project report needs a unique `## Workflow turn ID` heading with the actual ID and report text. End the response with `Workflow report: URL`. The [reader](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/profile_report.py) verifies the destination and section before showing the external link.

Suppose a Reviewer timed out. Find the card by assignee or status. The [card helper](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/code/dashboard_cards.py) can recover a clipped blocker from the latest matching blocked run, never from an older attempt. Change only the Reviewer, leaving the Developer and other cards alone. The helper checks the board and expected settings before saving. Refresh a stale view rather than replacing another operator's edit. A changed override that enables or retains Unsafe (host access outside the usual worker sandbox) needs explicit confirmation. Saving does not start a worker.

Relaunch checks the launcher lock, claim and lane. For Blocked or Scheduled it uses native unblock, so a failed review can return to Review with the recorded handoff. For Todo or Triage it checks that parents have finished before moving to Ready. Relaunch clears the operator marker. Resolve the underlying hold first. Ready means the card is queued, not that the gateway has claimed it.

## Scheduling

An active process alone doesn't establish that cron works. On Linux, `./setup.sh service enable` registers an optional systemd user service. [Service status](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/project_service.py#L159-L216) checks the project gateway's identity, a recent heartbeat from that process and a successful tick since startup. A sessions-only gateway can't run the schedule. The [supervisor](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/scripts/service_guard.py#L67-L142) tracks the original project and runtime directories, tolerates a brief rename, then stops the supervised server and descendants if the installation disappears. A new directory at the same path does not inherit the old service registration. This does not establish how an earlier macOS deployment behaved.

Use one gateway dispatcher for eligible work and independent review; turn automatic decomposition off. Do not have a second scheduler claim the same cards. A schedule proxy wakes every five minutes for periodic responsibilities. Merge system and project schedules by job and element name; a project may replace the profile, prompt list, mode or cadence. Resolve timezone and record claimed slots so a duplicate tick does not launch a duplicate pass. Serialize overlapping passes by profile: skip overlap, but report a genuine role failure.

In the [shipped schedule](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/code/cron.yaml), the strategic pass starts at 03:05 with planning followed by profile memory review. Tactical reconciliation runs at minute five every six hours; the Coordinator is its default assignment. Operational exception handling runs every ten minutes. These are defaults, not hard-coded responsibilities of profiles with those names. Run the proxy with `--check` to inspect the effective schedule without starting agents.

`./setup.sh cron show` prints the project override if one exists, otherwise the system file. For example, if it prints only `jobs: {operational: {enabled: false}}`, the project has paused operational work. Planning and reconciliation still inherit their schedules. To see the combined result, open Workflow or use the proxy check. Omitting `jobs` keeps inherited jobs, but `jobs: {}` removes them all. [The editor](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/project_setup.py#L102-L135) validates a temporary copy against the real project before saving. If someone else saves first, reopen the file rather than overwriting their change.

The schedule check tells you who will run, not what text they will receive or whether they ran. For `tactical / cards`, the [resolver](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/proxy_cron.py) puts `cron-prompts/cards.md` first. The next file, [the GitHub issue source](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/code/cron-prompts/issue-sources/github.md), selects `gh`, HTTPS checkout and the configured App. In project `cron.yaml`, use `integration_prompts` to replace only that second part. `append_prompts` adds instructions last. Setting `prompts` discards the entire inherited list, including its integration. Check the order in Workflow. All three choices can still print `cards=coordinator`. If the source is unavailable, reconciliation must stop before changing the queue.

[Cron](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/dashboard_cron.py) validates a project override against the current revision. A confirmed one-off runs one enabled element through the usual locks without consuming its scheduled slot or changing native pause. The [proxy](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/code/proxy_cron.py#L332-L365) keeps pending occurrences when a profile is busy. It records a stale initial slot without replay and checkpoints an admitted occurrence before starting its elements. A caught failure still lets siblings run. Check the turn report before assuming a saved slot means success.

## Intake and independent review

The [planning pass](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/code/cron-prompts/plan.md) checks one gap even when nothing merged. Planning records scope, deliverable, acceptance checks, priority and predecessors in the issue. Reconciliation compares it with existing cards, uses a stable key for retries, maps real prerequisites to native parent edges and leaves ambiguous dependencies out of Ready. Put the short purpose in the title. [Managed intake](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/roles.py#L253-L270) accepts only `## Worker links` and typed Markdown bullets in the body (Repository, Issue, Pull request or Wiki page). Triage and explicit holds do not become runnable just because there is capacity.

When dependencies clear, the gateway claims a ready card for its assigned Developer. That profile calls the named worker and validates its structured response, rather than doing the task itself. A `ready` response hands off durable links and verified candidate heads. For a newly reported draft, bind the remote URL, branch and head to the clean tested checkout. On caller timeout do not assume the worker quit: retain its claim until settlement and recheck any late verified receipt against the live head on recovery.

The Reviewer profile calls its own worker with current links, a separate session and review checkout. Check candidate heads before and after review. `changes_requested` sends actionable findings to the linked source and returns the card to its recorded Developer; `approved` records reviewed heads and completes native review. A changed head requires fresh evidence. Keep the board contract local-only: independent review accepts the card, while repository policy controls release.

For a failed review dispatch, unblock Review instead of submitting another implementation. Older cards can have an empty review request after a real delivery. [Recovery](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/role_evidence.py#L197-L321) reads settled Done or Archived history without rewriting it. It requires the latest independent completion, the same pair of profiles, a run ID on the latest request and one implementation claim before the newest delivery request. Intervening empty requests must be unclaimed, instantaneous routing records. A later change request, ambiguous run or mismatch in the reviewed PR set, commits or live bases stops recovery. Never search farther back for a more convenient approval.

The separate Developer and Reviewer memory passes can inspect board and linked evidence. Their [instructions](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/reviewer.md) restrict changes to memory and escalation records. Match a rejection to the candidate actually reviewed, so a later successful delivery does not erase the reason for rework. A timeout without a verdict is not a rejection.

The [Coordinator](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/coordinator.md) checks active cards against a private record of owners and next actions, including Done cards awaiting delivery. For a routing problem, a profile can [alert the Coordinator](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/roles.py#L209-L250) with `roles.py alert CARD review` (or `routing` or `publication`). Repeating the same open alert reuses it. The Coordinator reads `attention`, records the decision in the linked source and acknowledges the event. The alert changes neither lane nor assignee. Use `NEEDS YOU:` and the escalation hold only for a confirmed operator decision. The [operator narrowed this rule](https://github.com/milyin/hermes-kanban-workflow/issues/126) to a convention, not a new database trigger.

### What a receipt proves

The [managed tool hook](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/doc/WORKFLOW.md#L47-L55) rejects direct verdicts and free-text board writes. Native CLI and dashboard operations outside the hook can still change state. For a disputed handoff, check the linked publication, the runner's evidence reference and the native transition separately.

1. A Developer with a draft publishes test evidence under `## Verification`. Without a PR, the Developer posts a signed report on a linked issue or Wiki page. The launcher [reads it back](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/handoff_evidence.py#L50-L113) and saves its URL and a digest of the report section. For a Wiki page it also records the revision. Editing an unrelated section need not invalidate the delivery.
2. The Reviewer worker publishes a signed report on each candidate PR, or on a linked issue or Wiki page for work without a PR. The runner supplies a heading and a stamp, a line binding that report ID and verdict to the candidate. A PR stamp includes the head commit, base branch and PR base commit. The runner [checks for matching reports and rereads the candidates](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/worker.py#L595-L649). Review must keep the same links. For an issue-only delivery it compares the Developer's report URL, source and digest again.
3. If readback fails, keep the result private and retry the same handoff. A matching saved response can avoid another provider turn. A changed candidate needs [fresh review](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/worker.py#L441-L487). An evidence event can precede `request-changes`, so look for the [native transition](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/worker.py#L835-L874) before concluding the Developer has the card again. Interim stack acceptance leaves the card blocked for retargeting.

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

Both profiles use the [same parser](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/worker_contract.py#L134-L165). The four arrays must contain at least one valid URL between them. Omitting `issues` is invalid. Returning `issues: []` explicitly removes the issue, so include every link the next worker needs. A blocked worker must supply a nonblank reason and `links: null`. [PR #116](https://github.com/milyin/hermes-kanban-workflow/pull/116) fixed [#115](https://github.com/milyin/hermes-kanban-workflow/issues/115); it didn't change the bullet format.

If the worker omits `issues`, the [launcher requests corrected JSON](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/worker_contract.py#L172-L202) up to twice within the original dispatch budget. It supplies the schema and a diagnostic without quoting the response. Codex keeps the same thread and tool permissions, with instructions not to repeat work. Copilot resumes the same temporary session without shell permission or App credentials. If correction fails, the profile records `result_format_failure` and blocks once. It neither replaces links nor creates a candidate. An operator who takes control during Codex correction still supersedes the pending verdict.

The [handoff writer](https://github.com/milyin/hermes-kanban-workflow/blob/50e431b/workflow/worker.py#L199-L214) locks the board for a write, checks the active run and assignee, and reads the card again. If someone changed the destinations in the meantime, the writer stops rather than replacing their scope. Otherwise it preserves surrounding notes, removes matching legacy PR bullets for verified drafts and records an edit if the body changed. A link identifies draft 8. The separate review receipt records which commit the Reviewer accepted.

## Worker sessions

The profile supplies the worker preset. The job determines the role instructions. For example, `./setup.sh worker reviewer --agent copilot --check` tests the choice without saving it. Omit `--check` to save after a successful probe. [Setup](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/project_setup.py#L28-L99) clears the previous agent's model and host-mode overrides on a switch and keeps the project prompt. Run `./setup.sh worker reviewer` to read back the choice. `--default-model` clears a model override without switching agents.

```mermaid
flowchart TD
  Setup[Project setup] -->|preflights Copilot before saving| Preset[Profile worker.yaml]
  Gateway[Hermes gateway] -->|dispatches assigned profile| Launcher[Worker launcher]
  Launcher -->|reads on dispatch| Preset
  Launcher -->|applies role override from| Settings[Card settings]
  Launcher -->|opens or resumes thread| Codex[Codex app server]
  Launcher -->|runs or resumes saved session| Copilot[Copilot CLI]
  Operator -->|live or stopped takeover| Codex
  Operator -->|stopped takeover only| Copilot
  Policy[Administrator policy] -->|constrains launch mode| Copilot
  Codex -->|returns result| Parser[Shared result parser]
  Copilot -->|returns result| Parser
  Parser -->|passes valid result to| Handoff[Profile handoff]
```

At dispatch, [the resolver](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/worker_settings.py#L45-L55) applies the card's role override. A model from the preset only follows the same agent. Otherwise the default is `auto` for Copilot or the installation model for Codex. The [launcher](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/worker.py#L145-L235) combines common instructions, role instructions, optional profile prompt and named links. It passes a scratch workspace and result schema. The profile saves the run result before scratch cleanup.

Codex is the default. Start an app-server thread on first dispatch or resume the worker's saved thread for the board/card/profile. Record its ID and working directory. Advertise a live socket while the thread accepts connections. `./session.sh WORKER CARD_ID` displays user and assistant messages from persisted rollout history and follows live output without acquiring control. Multiple viewers can coexist. `--board BOARD` selects another board.

From the host, `--take` requests exclusive control. A live attachment keeps its original permissions. After intervention, wait for disconnect and idle, discard the automated verdict and park for operator routing. Record agreed scope in the issue or PR before returning the card to Ready.

For a stopped Codex thread, [the launcher](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/worker.py#L849-L905) verifies the role and saved path, resolves current access and GitHub App scope, then checks the server's effective permissions and `never` approval policy before opening the terminal. It can recreate a verified missing scratch directory empty. Recover files from a draft or repository. Archived or unverifiable sessions refuse takeover. Use the viewer instead.

Copilot uses a neutral launch directory and temporary private home. The operator's interactive login does not follow it. [The adapter](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/copilot_runner.py) uses an owner-only deployment credential outside Git, falling back to gateway injection only if the file is absent. The GitHub App authorizes repository operations, not inference. [PR #118](https://github.com/milyin/hermes-kanban-workflow/pull/118) added a managed shell challenge before saving a Copilot preset, including during bootstrap with `--copilot-worker PROFILE`. A card override does not run that setup probe. After changing the gateway environment, restart it after active turns finish.

Native sandboxing remains the default. A profile can opt into host mode under a separate [administrator policy](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/doc/PROJECT.md#L256-L262). A deployment can select protected policies for each mode without changing the machine default. An invalid selector stops launch. [Inherited Unsafe](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/scripts/worker_settings.py#L81-L121) requires a private grant matching this installation and preset. Explicit Managed on the card wins. Unsafe cannot override mandatory device policy.

Copilot normally shows the final response. [Saved takeover](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/worker.py#L803-L846) requires a stopped worker, the original directory identity, matching policy and repository permissions, and no pending correction. The operator holds the card lease and records decisions in the issue or PR. Requeue after exit, which supplies no verdict. The next Copilot dispatch replaces the private redacted history. `--forget-copilot` removes it. The [live steering assessment](https://github.com/milyin/hermes-kanban-workflow/issues/131) demonstrated mid-turn control with a [test adapter](https://github.com/milyin/hermes-kanban-workflow/issues/168#issuecomment-7696418369). The managed runner still uses a one-shot CLI process.

When testing this adapter, separate host policy from the project file. The [Copilot test fixture](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/tests/test_copilot_runner.py#L23-L60) gives each test its own Hermes home and sets permissions explicitly. Otherwise the developer's policy selector or default file permissions could stop the test before it reaches the condition it claims to check.

[Startup admission](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/host_admission.py) serializes launches by user and allows five seconds for memory usage to settle. On Linux the defaults defer a launch below 1024 MiB available or above 20% memory stall pressure over ten seconds. An unavailable measurement skips only that test. The gateway retries in the original lane without charging a worker failure. A deferred format correction resumes just that correction after checking the inputs, so the worker need not publish twice.

The [optional adaptive limit](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/doc/WORKFLOW.md#L76-L82) acts across a deployment's boards. It needs a dedicated managed configuration directory and a gateway that reloads it. A memory refusal sets the next claim limit to one. Waiting for the startup lock does not. Running turns finish, and a lease keeps new named turns from overlapping while the dispatcher catches up.

The [policy](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/admission_policy.py#L86-L146) waits for ten quiet minutes, a successful solo result and five minutes of healthy samples from the schedule proxy. It then tries the configured ceiling for fifteen minutes. Pressure during the trial extends the next quiet period to thirty minutes.

### Which timeout occurred?

The [native dispatcher](https://github.com/milyin/hermes-kanban-workflow/issues/171#issuecomment-7697742245) can already have started several role processes by the time the workflow checks whether to launch a provider. A pressure deferral at that point differs from a caller that stopped waiting. If the caller returns `pending`, ask the same tool for the existing dispatch's result. The worker may still be editing files.

The [earliest deadline](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/worker_contract.py#L48-L88) wins. The gateway defaults are 120 seconds for startup, 600 seconds without progress and 2,400 seconds overall. [Codex](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/codex_runner.py#L280-L290) counts new completed work on this turn. [Copilot](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/copilot_runner.py#L425-L445) counts assistant content and successful tool completions. A heartbeat alone buys no time.

On expiry the launcher stops its provider and keeps the checkout and any saved session. A startup or idle stop can allow [one continuation](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/worker.py#L335-L391) on the same card with the same worker, inputs and workspace. Time in the queue and format corrections count against the original expiry. Recover a verified publication first. Otherwise check the saved branches for existing PRs and reconcile the linked evidence before writing again. A separately authorized Codex restart can start a new budget after checking publication. Neither route substitutes for independent review.

## Publication and release

### When the base branch moves

The head is the proposed commit. The base is the branch that would receive it. A PR also exposes a snapshot of that branch, `baseRefOid`. On an open PR, [the release check](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/role_evidence.py#L299-L358) compares the snapshot with the reviewed commit. [It repeats the comparison before merge](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/workflow/role_evidence.py#L507-L524). Neither read independently resolves the destination branch.

For example, [the report for PR 205](https://github.com/milyin/hermes-kanban-workflow/pull/205#issuecomment-7755380505) and the PR both named `ee66d11` while `refs/heads/main` already pointed to `621243e`. The snapshot comparison passed. The [release rule](https://github.com/milyin/hermes-kanban-workflow/blob/621243e/doc/WORKFLOW.md#L55) still requires fresh review if the branch advances. Until [the proposed fix](https://github.com/milyin/hermes-kanban-workflow/issues/209) lands, compare the destination ref independently before release. If it differs, preserve the old report and review the new comparison. For an already merged PR, verify the landing on the intended branch instead of expecting that branch to stay still.

### From draft to release

Publish durable evidence before surrendering scratch. Push the tested branch, create or update its draft and describe verification. Read back the exact PR. For stacked work record the intended branch, base and predecessor in the linked source. Verify the predecessor revision. After it merges, integrate the final base, retarget the existing draft and review the new head.

Distinguish the account that writes from the profile that prepared the text. [Publication instructions](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/github_signature.py) ask profiles and named workers to sign GitHub issues, PRs, comments and reviews with installation, profile and model before any Verification section. An unresolved model may remain `auto` or `unknown`. A signature is not authorization. [Field Service](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/field_service.py) uses committed project guidance without its leading metadata, treats the diff as source material and adds attribution itself. It prefers the completed turn's model over resolved configuration.

[The Field Service identity fix](https://github.com/milyin/hermes-kanban-workflow/issues/101) covers both manual and scheduled upstream publication. After the uninstall guard, prepare any pending project branch push with its own repository grant. For a shared change, [the publisher](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/scripts/template_update.py#L271-L350) requires App write access to contents and pull requests, plus workflows when needed. Missing grants stop publication before either push. Use isolated HTTPS Git and the same shared-repository token for the draft API. A matching open PR head and body receipt avoid a duplicate write. Send the deferred project branch only after the update succeeds. These are ordered operations, not an atomic transaction across repositories.

After board acceptance, the release role checks the accepted head and base before marking a draft ready. Managed merge needs an authorized operator distinct from the PR author, that operator's current formal approval of the exact head, the intended final branch, a clean mergeable PR and passing checks. A failed gate leaves the PR unmerged. Verify delivery before archival. Planning consumes a separately keyed merge receipt only after checking the PR against the intended final branch and live code. Commit the receipt with the named model change or the reason none is needed. Historical archived review evidence can recover a missed notification; it does not authorize a new release.

Include the [resolved model and reasoning effort](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/github_signature.py) when supplied. Omit unknown effort.

If an accepted head needs [rework](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/role_evidence.py#L542-L703), keep the card Done and block merge while the release helper restores draft status and dismisses any superseded operator approval. Pin that review by ID. Only if the current head lacks a decision may the helper look at heads previously accepted on this card for this PR. Retry the same operation after a partial failure. Verify GitHub before returning the original card to its implementer. The new head needs fresh independent review and release approval.

Earlier design references: [shared policy](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/worker_sandbox.py#L22-L53), [Copilot translation](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/workflow/copilot_runner.py#L261-L288), [original setup sequence](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/install.py#L820-L882), [preset writer](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/project_setup.py#L54-L105), [pending marker](https://github.com/milyin/hermes-kanban-workflow/blob/85d0f17/scripts/install.py#L958-L975), [installer proposals](https://github.com/milyin/hermes-kanban-workflow/issues/172#issuecomment-7701243691), [planning](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/code/cron-prompts/plan.md), [coordination](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/coordinator.md) and [generated comments](https://github.com/milyin/hermes-kanban-workflow/blob/669db81/workflow/comment_text.py).

## Which checks count

Suppose draft 8 has been reviewed and the operator has approved its current commit. GitHub reports no checks. The [release validator](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/role_evidence.py#L337-L409) distinguishes a repository that explicitly accepts this from one whose maintainer never decided.

```mermaid
flowchart TD
  Head[Reviewed commit] -->|read GitHub summary| Any{Any checks?}
  Any -->|No| Empty{Explicit empty list?}
  Empty -->|No| Stop[Stop merge]
  Empty -->|Yes| Pass[Check gate passed]
  Any -->|Yes| State{All successful, neutral or skipped?}
  State -->|No| Stop
  State -->|Yes| Named{Required names?}
  Named -->|No| Pass
  Named -->|Yes| Exact{Each succeeded on this commit?}
  Exact -->|No| Stop
  Exact -->|Yes| Pass
```

- `required_checks: []` allows an empty summary. It never excuses a pending or failed check that GitHub does report.
- Omitting `required_checks` blocks an empty summary. A nonempty summary must still contain only successful, neutral or skipped results.
- `required_checks: [build]` also requires a successful check run named `build` or a successful status context with that name on the exact head. A skipped build or a green build on yesterday's commit cannot substitute.

Check the policy and commit before retrying. Passing this check does not grant merge authority. After merge, the validator checks the recorded merge commit against the target branch. A squash merge can produce a different commit from the one the Reviewer tested. Keep both identities in their respective records. [Empty-summary tests](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/tests/test_release_check_policy.py) · [Exact-head test](https://github.com/milyin/hermes-kanban-workflow/blob/c1e90bc/workflow/tests/test_roles.py#L263-L274)
