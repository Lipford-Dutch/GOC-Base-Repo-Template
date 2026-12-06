# Workspace layout and naming

This standard gives each project one identity and a clear source of truth. Apply it to new work; migrate existing work in reviewed, reversible batches. An old name or duplicate-looking folder is not a reason to relocate it.

## Canonical homes

| Item | Canonical home |
| --- | --- |
| Code, source-controlled docs, and release definitions | One repository per independently versioned deliverable, under the responsible owner |
| Engineering actions and decisions | The repository's issue tracker and numbered architecture decision records |
| Approved business files and deliverables | The owning team's access-controlled document workspace |
| Chats and research | A project conversation container that links to canonical artifacts |
| Recurring execution | Exactly one authoritative scheduler per routine, with its owner and runbook recorded |
| Deployed state | Runtime inventory with environment, revision or image digest, health, and rollback evidence |
| Backups and legacy references | Separate protected storage, not an active checkout |

Maintain a private project register. A project may link to multiple repos, artifacts, or environments without copying them. The register holds the project key, owner, access boundary, goal and acceptance condition, lifecycle, last verified evidence/date, next action, canonical links, and outstanding risks. Track release and deployment separately from delivery lifecycle. A merged change is not a release; a release is not a healthy deployment. Mark work completed only against agreed acceptance evidence and cancelled only on an explicit owner decision.

## Reference folder layout

```text
<workspace>/
  repos/<git-owner>/<project-slug>/              # baseline checkout
  worktrees/<git-owner>/<project-slug>/<task>/   # branch-specific work
  scratch/<project-slug>/<date>-<task>/          # temporary exports and experiments

<approved-document-workspace>/
  projects/<project-slug>/
    00-index/
    10-working/
    20-approved/
    90-archive/

<runtime-root>/<environment>/<service>/          # deployed configuration and state
<backup-root>/<system>/<backup-date>/            # protected backup boundary
```

These are logical roots, not fixed system paths. Keep Git checkouts outside bidirectional cloud-sync directories. Register tool-managed worktrees where they already exist; never move a linked worktree as an ordinary directory. Keep runtime data, database volumes, secrets, backups, and customer documents outside source checkouts. Do not treat org-wide repository inventories as public portfolio content.

## Naming rules

- Project slug: lowercase ASCII words separated by hyphens, such as `example-portal`. Use a stable key (for example `ENG-example-portal`) to correlate repositories, tasks, chats, and files. Document existing names as aliases; do not rename a repo or domain just for style.
- Branch: `feat/123-short-scope`, `fix/123-short-scope`, or `docs/123-short-scope`. Use one task/branch per agent session and open a pull request against the protected default branch.
- Chat Project: `Area · Project Name`. Chat title: `YYYY-MM-DD | project-slug | outcome or topic`. When possible, move vetted chats only within the same access and memory boundary; link rather than move when permissions would change.
- Controlled working document: `project-slug--artifact--YYYY-MM-DD--v1.0.ext`. Include document ID, status, classification, effective date, owner, and revision history in the document. Use the same naming in the index and keep approved versions distinct from drafts.
- Routine: `area/project-slug/verb-object`, adapted to the scheduler's allowed characters. Record purpose, owner, cadence/time zone or trigger, execution location, last result, evidence, and stop or escalation rule.

## Non-code work and routines

Organize by outcome and audience, not by which assistant or application created the work. Keep client, personal, and restricted work in separate approved locations. Use one intake queue, one project register, and one task record per action. Keep reference material separate from commitments. Give each task an owner, a next action, and a due date only when one is agreed. Suggested lifecycle: proposed, active, waiting, paused, completed, cancelled, reference, and unverified. Review active and waiting work weekly; review routines for stale ownership, failures, duplicate schedules, and restore evidence monthly.

## Safe consolidation

1. Inventory paths, origin, branch and commit, worktree relationship, changed/untracked files, and local-only commits. Check sharing, automation/deploy references, and runtime mounts separately. Stop if status cannot be read; a path name, date, or cached remote tracking ref is not proof of equivalence.
2. Select the canonical owner and location. Classify each other copy as linked worktree, reference, verified redundant, or hold for unique/unreadable content. Verify backup and recovery before any move.
3. Pilot one low-risk project using a reversible copy or fresh checkout. Preserve outstanding changes in the original access boundary; do not push local-only material until reviewed. Run an ordinary build or smoke check and verify links, permissions, and any scheduled consumers.
4. Update the index, track the previous location and rollback window, and get owner review before retiring any original. Separate source migrations from live-service cutovers. Never place machine paths, private repo names, client data, or audit contents in a public standard.
