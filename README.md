# Birgus test

**This repository is only for testing [Birgus](https://github.com/hemocyte/birgus).** Don't use anything from it. Its
releases, tags and pull requests come from tests, and some of them fail on purpose.

It has two packages, so that the tests cover separate versions and one package that contains another:

| Package | What it is |
| --- | --- |
| `core` | A library with one function |
| `cli` | A program that uses `core` |

The settings of Birgus are in `birgus.toml`.

## Test a Birgus

[birgus-commit](birgus-commit) has the full commit of `hemocyte/birgus` that the workflows build and run, with the action
from the same commit. It can be from any branch that's on GitHub.

- **`birgus check`** runs on every pull request. Change `birgus-commit` and whatever the test needs in one pull request,
  and look at the job `Birgus`. It needs no merge, so several tests can run at the same time.
- **`birgus release` and `birgus pr`** run after a merge, with the `birgus-commit` that's on `main`. Only one test can do
  that at a time, because they share `main`. [AGENTS.md](AGENTS.md) says how to take turns.
- **A Birgus that stops halfway** comes from a file `fault.patch` with a change to Birgus. Only the release workflow
  applies it.

`main` has the same rules as in the real repositories. Nobody can change or delete a tag or a published release, so each
test goes on from the last versions.

The versions start at 0.10.0. An older repository with this name had releases up to `core` 0.2.1 and `cli` 0.4.0, and
GitHub never allows the tag of an immutable release again, also not after the repository was deleted.
