# AGENTS.md

Public, secretless stage-zero bootstrap scripts served from `bootstrap.yaronhersh.xyz`.

## Workflow

- **Ticket-first:** Tie repo changes to a GitHub issue in this repo (search open issues, reuse a match or create one first) and link it in the PR (`Fixes #N` / `Refs #N`). Exempt: pure Q&A, merge/label ops on an existing linked PR, or an explicit owner skip.
- **Branch & merge:** Work on a feature branch and rebase-merge via `pack-merge-safe <pr>` (from `yhersh-packs`). Never force-push `main`; verify rebase-merged work by patch/content, not pre-rebase SHAs.
- **Local verification (merge gate):** Run `npm test` before pushing or merging. Local CI is the merge gate; GitHub-hosted Actions stay disabled or `workflow_dispatch`-only.
- **Pre-push guards (`yhersh-packs`):**
  ```bash
  pack-secret-scan
  pack-file-size
  npm test
  ```
  Aim for `<=400` lines per source file; split files `>800` lines in a pure-move PR before behavior changes (generated, vendored, lock, fixture, and changelog files exempt). Keep PRs under ~500 lines.
- **Review:** Agentic only — never request human reviewers or approvals. Run `pack-ocr-review --preflight` then `pack-ocr-review` on demand when reviewing a PR (paid bots are optional extras, triggered only explicitly). Automatic PR-open review bots stay off; never enable or recommend enabling them.
- **Secrets:** Never read, print, commit, or pass credentials through `argv`; supply secrets only through environment wrappers.
- **Attribution:** Include an honest `Co-Authored-By:` trailer attributing whichever AI authored the commit.

## Repo Guardrails

- This repository is **public**. No secrets, tokens, auth keys, or private hostnames in code, tests, fixtures, or CI.
- Scripts are bundled into the Worker at build time; never fetch them from GitHub at request time.
- Deploying the Worker or touching DNS/routes is an operator action, never part of a PR.
