# cloud-foundations

Hands-on labs from Phase 0 of my path to Cloud Engineer (security + FinOps).
Each folder holds a mini-project, the problems I broke on purpose and how I diagnosed them.

## Structure

| Folder | Content |
|---|---|
| `git/` | Git & GitHub Flow lab: conflicts, reverts, stash, secret scanning |
| `linux/` | Linux VM running nginx: break, diagnose, fix, harden |
| `networking/` | Lab network with router and NAT, subnetting, port audit |
| `bash/` | Server health-check script run by cron |
| `capstone/` | Final integration project: everything above in one setup |

## Progress

- [ ] Git
- [ ] Linux
- [ ] Networking
- [ ] Bash
- [ ] Capstone

## Collaboration rules

This repo follows **GitHub Flow**:

1. `main` is protected: no direct pushes, every change goes through a pull request.
2. Branches are short-lived and named by type: `feat/`, `fix/`, `docs/`, `chore/`.
3. Commit messages are in English, in the imperative mood: `Add nginx diagnosis notes`.
4. Pull requests explain **what** changes and **why**, and are merged with *Squash and merge*.
5. Branches are deleted after merging.

## Security

- No secrets in the repo: keys, `.env` files and Terraform state are excluded in `.gitignore`.
- The repo is scanned with gitleaks before each milestone.
- Credentials are never used for testing, not even fake-looking real ones.
