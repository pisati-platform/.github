<!--
SPDX-License-Identifier: BSD-2-Clause
SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee>
-->

# Contributing to pisati-platform

Thanks for helping. A few rules hold across every pisati-platform repository.

## Commits

- Write the first line as `type(area): subject`, for example
  `fix(feed): keep the order of posts`. This form is called
  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
  The area is optional. Write the subject as an order: "fix", not "fixed".
- Use one of these types:
  - `feat`: something new for the people who use the project
  - `fix`: a fault repaired
  - `perf`: the same result, faster or with less memory
  - `revert`: an earlier change taken back
  - `docs`: documentation only
  - `test`: tests only
  - `refactor`: code rewritten, with the same behaviour
  - `build`: how the project is built
  - `ci`: the workflows that check it
  - `chore`: everything else
- If people must change something on their side after your change, put a `!`
  before the colon, as in `feat(config)!: …`. Say what they must do in a line
  `BREAKING CHANGE: …` at the end of the body, above any trailers.
- After the first line, leave a blank line. Then say *why* the change is
  needed, not only what it does, in lines of about 75 characters.
- Give your pull request a title in the same form, at most 65 characters
  long. All its commits become one commit on main, and the title becomes its
  first line. A check reads the title, and the next version number and the
  release notes are made from it.
- Sign every commit (`git commit -S`). The main branch accepts only
  verified signatures.
- Work done with an LLM's help ends its body with two trailers, and
  nothing else credits the model:

  ```
  Developed-by: Your Name <you@example.com>
  Assisted-by: <Vendor:model-name>
  ```

## Before you open a pull request

- Run `just ci`. It runs every gate CI runs, with the tool versions
  pinned in `mise.toml` (`just setup` installs them).
- Every file carries an SPDX licence header (REUSE); files that cannot
  carry one get a `.license` file beside them.
- A test you add should fail without your change. Show that it can.

Pull requests from forks wait for a maintainer to approve their workflow
runs before CI starts. In `pisati` and `infra` some checks still fail then,
whatever you changed: they need a login that GitHub never gives a fork's
run. Nothing is wrong with your work. Once a maintainer has read it, they
open your commits again from a branch in the repository, where every check
runs.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
