# Git Workflows — Team Decisions

## Team
- Owner: tuaans18
- Collaborator: nguyenductuan12
- Repo: tuaans18/day22-git-practice
- Decision date: 2026-05-23

## Three Decisions
- **Branch model:** GitHub Flow — main + feature/* branches via PR
- **Review gate:** 1 required approval, no self-merge
- **Merge strategy:** Squash — clean linear history on main

## Branch Naming
- feature/[name]/short-description
- fix/[name]/short-description
- docs/[name]/short-description

## Conventional Commits
- feat, fix, chore, docs, refactor, test, ci
- Scopes: git-workflows, docs, infra

## Branch Protection
- Require PR: yes
- Required approvals: 1
- Dismiss stale approvals: yes
- Block force push: yes
- Restrict deletions: yes

## Anti-patterns
- No direct push to main
- No self-approve own PR
- No PRs > 500 lines