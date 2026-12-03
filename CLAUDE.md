# CLAUDE.md

Thin wrapper around the pinned upstream `k3s-io/k3s-ansible` playbook for the
4-node homelab cluster. Layout, usage and the git workflow are in `README.md`.

## Git workflow

Trunk-based; the rules are in `README.md` ("Git workflow"). For Claude:

- Never commit on `main`. Before the first edit of a task, run
  `git switch main && git pull --ff-only && git switch -c <type>/<name>`.
  One task, one branch.
- Commit and push only when the user asks. Open the pull request with
  `gh pr create`, its title written as a Conventional Commit;
  `gh pr checks --watch --required` waits for CI.
- Merge only on the user's word and with CI green: `gh pr merge --rebase`.
  Never pass `--admin`. Afterwards return to `main` and pull; the local branch
  needs `git branch -D`, which the user runs.

## Checks and runs

- Before pushing, run what CI runs: `uvx yamllint --strict .`,
  `uvx --from ansible-lint --with ansible ansible-lint`,
  `ansible-playbook site.yml --syntax-check`.
- A real run uses sudo on the nodes (`become`), so hand the command to the
  user. A dry run of a play that only touches world-readable files works
  without root: `ansible-playbook site.yml --tags <tag> --check --diff -e ansible_become=false`.
