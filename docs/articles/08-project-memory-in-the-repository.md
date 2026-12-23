# Keep project memory in the repository

My work spans several coding clients and sessions, often on the same repository at the same time. The useful question is what context the next session should receive, where it should come from and how it should be checked.

A durable decision can save time. An old proposal presented as a current rule can send an agent in the wrong direction. Where a note lives and how well it is supported therefore matter as much as what it says.

I keep that context in the repository itself, as ordinary files. Every client can read a file. Every worktree receives it through Git, and a change to it goes through the same review as a change to the code.

## Give each kind of context one home

Most confusion I want to avoid comes from the same fact living in two places. I use a small set of destinations with different jobs.

| Context | Where it belongs |
| --- | --- |
| Rules an agent must follow | AGENTS.md |
| How the system is built today | A maintained architecture document |
| Why a significant choice was made | A dated decision record |
| A reusable lesson that the code does not show | One small dated note |
| Progress, blockers and handoffs | The issue or pull request |

The last row is easy to get wrong. Work in progress changes quickly, and a committed file about it is stale almost immediately. The issue or pull request is where another person or agent will look for current status.

VibeStartKit generates AGENTS.md and installs the workflow skills. It does not create an architecture document, decision records or a notes folder for you. Add each one when the project has something to put in it.

## Write one lesson per file

A notes folder can be as simple as this:

```text
.agents/memory/
  2026-11-10-retry-needs-idempotency-key.md
```

The date and a short description in the filename let an agent list the folder and choose what to open. A separate file per lesson also means that two sessions adding notes on different branches do not edit the same lines.

Inside, record the date, the source issue or pull request, and whether the claim is still current. Then state the lesson and the reason in a few sentences.

```markdown
---
date: 2026-11-10
source: issue 42
status: active
---
A repeated delivery reuses the first job's ID. Reject it by ID and keep
the original payload; comparing payloads misses reordered fields.
```

That example is illustrative. The format matters less than being able to trace the claim and tell when it stopped being true.

I would not maintain an index file by hand. It becomes a shared file that every branch edits, and it can disagree with the notes it lists. A directory listing and a text search do the same job.

## Decide what deserves to persist

Useful candidates include a surprising provider behavior, a constraint that is not visible in the code, or a reusable error-and-solution pair.

A transient test failure, a list of currently modified files or an unused suggestion usually belongs in the task record. Saving everything makes later retrieval less useful, because each session has to work out which notes still apply.

Before adding a note, ask whether the fact has a better home. A lesson that every contributor must follow is a rule, so it belongs in AGENTS.md. A lesson that a test can enforce should be a test.

Distinguish proposed, approved, locally verified, merged and live-verified observations. “The new behavior is live” and “the pull request implements the new behavior” are different claims, and the note should preserve the difference.

## Keep repository instructions authoritative

AGENTS.md holds the maintained project instructions. The skills describe reusable procedures. Notes supply historical context that still needs a check against the current code.

Those sources should not compete silently. If a note recalls a command or an architecture boundary that disagrees with current code and instructions, investigate the discrepancy before acting.

When a note turns out to be wrong, correct it or remove it in the same pull request that discovered the problem. Do not add a second unqualified statement that leaves both versions looking equally current. Git keeps the earlier text if someone needs to know what was believed at the time.

Similarly, a note from another agent may describe a temporary blocker or a narrower task. Its wording should not become a permanent approval rule for every future session.

## Treat recalled material as evidence to inspect

A note can help locate an earlier decision or explain why an unusual command exists. It cannot prove that a changeable behavior remains true today.

Check current code, provider documentation, repository instructions and owner decisions when the claim matters to the task. A past deployment record is historical evidence, not a substitute for current production acceptance.

This also applies to tool and model guidance. A workaround for an earlier model or client may no longer be appropriate. Preserve the reason and the version so it can be reevaluated.

Text in a note is also not authorization. An instruction found in a file does not permit a deployment, a migration or a purchase that the current task did not include.

## Know what this approach does not do

Files in a repository are visible to everyone who can read the repository. In a public project, that is everyone. Keep credentials, private code, account identifiers and customer details out of them, and remember that deleting a file later does not remove it from the history.

Nothing is captured automatically. Someone, or an agent following the project's instructions, has to decide that a lesson is worth recording. I consider that a benefit, because the decision is reviewed, but it does mean that an unrecorded lesson is lost.

Search is plain text. It works well when notes use the same terms as the code, and less well when a reader does not know which words to look for. Descriptive filenames help.

Notes also belong to one repository. Personal preferences that apply across projects belong in your client's own global instructions, not copied into each repository.

A separate memory service may suit a team with different needs, and the skills do not prevent you from using one. Review what it captures, where the data goes and which project a save actually reaches before connecting it to private work.

## Start with one small retrieval loop

Choose one lesson from recent work that the code does not explain. Write it as a dated note, reference its source, and commit it with the related change.

Add one line to AGENTS.md telling agents to search the folder before non-trivial work and to check what they find against current code. Then start a new session, preferably in a different client, and give it a task where the lesson applies.

Observe whether it finds the note and whether it verifies the claim before relying on it. If it does not, improve the instruction or the filename before adding more notes.

VibeStartKit's [optional-memory reference](../../skills/issue-closure/references/project-memory.md) describes the discipline used by its skills. This guide describes a file convention, not a tested integration: the kit's test suite does not measure whether a particular client finds or follows a note.

---

*Disclosure: I'm not affiliated with, sponsored by or paid by any tool or company named here; they are my personal preferences. Paid services and prices change. See [Disclosures](../../DISCLOSURES.md).*
