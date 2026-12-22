# Pull requests

How we write, prove, review and merge a pull request. It applies to people and to agents. The rules of a
repository (`CONTRIBUTING.md`, `CLAUDE.md`) come on top, and win when they differ.

The idea behind all of it: **a reviewer must be able to decide from the pull request alone.** What it is for,
what can break, the proof that it works, and whether it can be merged now.

## Title

The title becomes the commit on `main`. In English, [Conventional Commits](https://www.conventionalcommits.org):

```
type(scope): imperative lowercase summary (TICKET)
```

- `type`: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `ci`, `build`, `chore`.
- `scope`: the area, short. No scope for `ci`.
- About 72 characters, no final period. In a stack, add the position: `(ABC-50, 2/4)`.
- Leave out what will change before the merge, such as the number of a migration.

| Write | Not |
|---|---|
| `fix(sync): keep the read state of a moved message (ABC-12)` | `Fixed sync bug` |
| `feat(import): add the ZIP upload (ABC-50, 3/4)` | `Importer 2: the author can upload` |

## Body

The [template](../PULL_REQUEST_TEMPLATE.md) gives the sections. Two of them do most of the work:

- **What is this code for?** speaks to somebody who did not write it. They decide from this part whether the
  change is worth having.
- **Implementation notes** speak to the next developer or agent. They hold what the diff does not show: why this
  way, what must stay true, what was tried and left out.

If a tool or a bot writes a block in the body, change only your own lines. Never paste a whole old body back.

## Size and stacks

- One change per pull request. If a reviewer, human or bot, cannot read all of it, split it.
- When one depends on another, make a **stack**: the base of each one is the branch of the one before. Write the
  order at the top of each body.
- A stack is merged from the bottom up, never in another order. Before each merge, check that the page says
  "into `main`": a pull request merged into the branch below it shows "Merged", and its code never reaches `main`.
- A fix goes in the lowest pull request that needs it, then down the stack in one pass. Do not push the commits of
  one open pull request to the branch of another: GitHub can mark it as merged.

## Critical changes

A change is critical when a mistake is hard to undo or reaches people outside the team:

- a database migration or a copy of data;
- sign-in, access rights, security, privacy, secrets;
- a public contract: an API, a file format, a plugin, a command line;
- payment, legal text;
- CI, release and deployment.

Start its body with `**CRITICAL**` and the reason, and fill in **Risk and rollback**. A maintainer reads it and
merges it. Automation never does.

If it must wait, say so at the top: `> ⛔ Merge order: after #123 (reason)`. A green pull request with no such line
reads as "merge me".

## Proof

Tests show that the code does what its author thought. A proof shows that the product does what a person expects.

| The change touches | The proof |
|---|---|
| a screen | a recording of the whole journey in a real browser |
| an API, a command, a script | the real call and its output |
| a migration | on a disposable database: the run, the run under concurrent writes, the way back |
| performance | the numbers before and after, and the size of the data |
| documentation, CI or tests only | `No recording: <reason>` |

- Put it in a comment, so that a new proof needs no push, and link it in **Recordings and screenshots**.
- Name the commit it was made on. Make it again if the behavior changed since.
- Use test data only, and never upload a private screen to a public place.

## Draft or ready

A draft says "do not look yet". Take a pull request out of draft as soon as somebody can review it. In a stack, do it
one by one from the bottom, without waiting for the top.

Before you do, check on the pull request itself, not from memory:

- [ ] no conflict with its base;
- [ ] checks green, or a red one explained with a link to its fix;
- [ ] the proof is there;
- [ ] each review comment has an answer;
- [ ] the merge order is written, if there is one.

Then tell the reviewer: the link, what to look at first, and what stops the merge, if anything.

## Review

- Each comment gets a **fix**, with a test that fails without it, or a **refutation**, with the fact that proves it
  wrong: the line, the test, the measure. "Won't fix" alone is not an answer.
- Before you fix one place, look for the same mistake in the others. When every comment points at the same cause, fix
  the cause.
- Batch the fixes of a round in one push.
- Once a pull request is announced as ready, do not push to it without telling the reviewer.

With [Kentō](https://github.com/sakuga-software/kento), our review bot:

- The bar is **4/5 or more on the last commit**, with nothing blocking.
- `@kento-review balanced` or `heavy` asks for a deeper review. Use it for a critical change, or when the review says
  that it did not read a file.
- `@kento-review resolve` after a push that fixes its findings.
- `@kento-review reject <cause>` only for a finding that is **false**, with the fact in the cause. Never to raise a
  score. For a P0 or a P1, somebody other than the author checks the fact first.
- A good score on a partial review covers only what was read. Say what was not.

## Merge

All of these, at the moment of the merge:

- [ ] every check is green on the last commit;
- [ ] the branch is up to date with `main`: two pull requests that are green alone can break it together;
- [ ] the review is on the last commit, and no thread is open;
- [ ] the proof is linked;
- [ ] it is not critical, or a maintainer merges it;
- [ ] its merge order allows it.
- [ ] its base is `main`.

Squash, one pull request at a time in a repository. Then check that the commit is on `main` before you close the ticket. A red `main` comes before any new work.

## Migrations

- Add, copy, switch, then remove, each in its own release. The previous release must still run on the new schema.
- Do not wait for a lock without a limit: give up, change nothing, and let the deployment run again.
- Write the way back, and try it.
- Two branches can take the same number. Take the final one just before the merge, from `main`.

## For agents

- `gh pr create --body` and the API skip the template: read it and fill it in.
- Report what you checked and what you did not. "Should pass" is not a result.
- Do not bypass a hook, a failed check or a refused permission. Say what stopped you.
- Do not merge, unless a maintainer gave you that right for this kind of change.
