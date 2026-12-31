# Instructions for agents

Read [README.md](README.md) first. This repository only tests [Birgus](https://github.com/hemocyte/birgus), whose
`AGENTS.md` and `docs/plan.md` have the rules and the plan.

## Take turns on `main`

Several agents test here at the same time. A pull request that you don't merge needs no turn. Before you merge
anything:

1. Look for an open issue from the maintainer's account whose title starts with `Turn:`. If there's one, wait until it's
   closed.
2. Open your own, such as `Turn: release branches`. If two are open, the one with the lower number goes first.
3. Test. Only merge your own pull requests, and the release pull requests that come from them.
4. Leave `main` as the next one needs it: no `fault.patch`, no open release pull request that you still need, and
   `birgus.toml` and the workflows as they were. Then close your issue.

## Rules

- Never push to `main`. The rules on GitHub are the same as in the real repositories, because that's what gets tested.
- Tags and releases come from Birgus in the workflow. Ask the maintainer before you make a tag or delete a draft by hand.
- Only the maintainer changes the settings and the App. They're in [hemocyte/.github](https://github.com/hemocyte/.github).
- Give actions in workflows as a full commit with the version in a comment. Pass titles, branch names and other outside
  text to shell commands in environment variables.
- Never write a private email address or a secret in a file. This repository is public.
