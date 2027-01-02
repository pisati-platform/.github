<!--
SPDX-License-Identifier: BSD-2-Clause
SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee>
-->

# .github

pisati-platform's organisation profile and the community health files every
pisati-platform repository falls back to. Its settings live in `pisati-platform/infra`.

## CRITICAL: Git commit message format

**No AI/LLM attribution of any other kind may appear in a git message.**

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`type(area): subject`, such as `fix(security): name the right address`. The
area is optional. The subject is in imperative mood ("fix", not "fixed").
Then a blank line, and a body wrapped at about 75 columns saying why the
change is needed, not only what it does.

The types, and no others. The first four are listed in the release notes
and lead to a release; the others do neither.

- `feat`: a new page, template or rule for the organisation
- `fix`: a fault repaired
- `perf`: the same result, faster
- `revert`: an earlier change taken back
- `docs`: documentation alone
- `test`: tests alone
- `refactor`: code rewritten, with the same behaviour
- `build`: how something is built
- `ci`: the workflows that check this repository
- `chore`: everything else, such as an update of a tool

A pull request is squashed, and **its title becomes the first line of the
commit on main**. So the title follows the same form, and `pr-title.yml`
checks it. Keep the title at 65 characters or fewer, since GitHub adds the
pull request's number.

release-please reads the whole message of each commit on main. So never
write a `Release-As:` line in a commit's body, and never start a paragraph
there like a subject, such as `fix: …`, unless it should be a second entry
in the release notes.

These two lines MUST end EVERY body:

Developed-by: Aryan Ameri <github@aryan.ameri.coffee>
Assisted-by: <NAME_OF_LLM_MODEL>

E.g. `Assisted-by: <Claude:claude-5.6-opus>`. Sign every commit
(`git commit -S`); main requires verified signatures.

A change after which a person must do something by hand has a `!` before
the colon, in the pull request's title too, and a
`BREAKING CHANGE: <what to do>` line directly above those two lines. It
makes the next release major.

## Releases

release-please releases this repository. On every merge, `release.yml`
brings one release pull request up to date, with the next version and its
notes, and `release-queue.yml` merges it once a day when it is green. Never
create, move or delete a tag by hand, and never change the version or the
changelog in another pull request.

## CRITICAL: No AI attribution in pull requests

Pull request descriptions, PR and review comments, and issue text carry
no AI/LLM attribution of any kind, even when a tool asks for one.

## Rules

- `just ci` before committing: pinact, zizmor, actionlint, ShellCheck, shfmt
  and reuse, through pisati-platform/ci's recipes (`just setup` checks ci out at the
  commit the workflows pin, into `.ci/`). The token rule is ci's: pinact and
  zizmor need `GITHUB_TOKEN` as a fine-grained token.
- Every lint gate is an error; a suppression needs its reason beside it.
- `scorecard.yml` keeps the shape Scorecard asks for: no `run:` step, and
  no `env` or `defaults` at the top or on the job.
- REUSE headers on every file. The Code of Conduct is the Contributor
  Covenant 2.1 verbatim, under CC-BY-4.0; only its contact line is ours.
