# Plan: Auto-merge Dependabot minor and patch updates

Delivery: autonomous. Codex: no. Status: accepted (2026-12-29)
Reference: ~/.agents/campaigns/dependabot-auto-merge/reference-plan.md @ 8b064d142719
Deviations: none

## Problem

Dependabot PRs in personal repositories wait for a manual merge. Etienne wants them to merge on their own when all required checks pass and the bump is a minor or patch update.

## Behaviour

- A Dependabot PR gets auto-merge enabled (squash) when all of these hold:
    - `update-type` is `version-update:semver-patch` or `version-update:semver-minor`.
    - The PR author is `dependabot[bot]`.
    - `package-ecosystem` is not `github-actions`.
    - The PR updates one dependency (a grouped PR is skipped).
- GitHub merges it only after every required check is green.
- Every other PR stays untouched: major bumps, human PRs, Actions bumps, grouped PRs.
- A repository that has no required status check is not enrolled. The worker reports `Question:` and waits for Etienne's answer; the repository then stays `paused`.

## Design

Add `.github/workflows/dependabot-auto-merge.yml` to each repository.

- Trigger: `pull_request` (never `pull_request_target`). No checkout step.
- Job `if`: `github.event.pull_request.user.login == 'dependabot[bot]'`.
- Permissions: `contents: write`, `pull-requests: write`.
- Step 1 `metadata`: `dependabot/fetch-metadata`, pinned by full commit SHA with a `# v2.x.y` comment. The worker looks up the current v2 SHA.
- Step 2, only when the Behaviour conditions hold: `gh pr merge --auto --squash "$PR_URL"` with `env: PR_URL: ${{ github.event.pull_request.html_url }}` and `GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}`.
- The worker checks the `fetch-metadata` docs for the grouped-PR outputs, and skips a grouped PR by the documented output.

Preflight per repository, read-only, before the workflow PR:

- `allow_squash_merge` is true; no required review blocks merge; note a strict up-to-date rule.
- The default branch requires CI check(s). Required names match jobs that always run on Dependabot PRs, with no matrix or path-filter gap and no test that skips without secrets.
- Any mismatch goes to Etienne as one `Question:`. The worker changes no protection by itself.

Settings, after the workflow PR merges and Etienne approves the exact `gh api` payload shown by the worker:

- `allow_auto_merge: true`.
- Protection changes only if Etienne asked for them in an answer.

## Scope

29 personal repositories in the campaign ledger. A fork, an archived repository or one without `dependabot.yml` is dropped with a reason.

## Files

- `.github/workflows/dependabot-auto-merge.yml` (new).
- No change to `dependabot.yml`.

## Proof

- `actionlint` passes on the new file where the repository has it, or `yamllint` otherwise.
- Delivery evidence: lint plus the preflight result (`allow_auto_merge`, required checks, squash setting). Workers never trigger Dependabot with a comment (rule 6).
- Follow-up, outside delivery: the next natural Dependabot patch or minor PR shows "Auto-merge enabled" and merges when green; a major PR does not.

## Risks

- Rule 13: "accepted" on this plan approves exactly the new workflow file, and the repository settings change named under Design after Etienne sees the payload.
- `dependabot/fetch-metadata` runs with write permissions. SHA pin limits that risk.
- A minor bump can break what CI does not cover. A `0.y` minor and a runtime or base-image bump (`rails`, `ruby`, Docker `FROM`) can break more. Etienne accepts this risk for production dependencies, because he asked for minor and patch bumps. The worker reports any `0.x` or `rails`/`ruby` dependency it finds in the repository, so Etienne can ask for an exclusion.

## Rollback

Delete the workflow file, set `allow_auto_merge: false`, run `gh pr merge --disable-auto` on open Dependabot PRs.

## Repository facts

- Ruby: `required_ruby_version >= 4.0` in `libambx.gemspec`; CI uses Ruby 4.0. No `.ruby-version` file.
- Test: `bundle exec rake test` (one Rake test task per `spec/**/*_spec.rb`). CI also runs `gem build libambx.gemspec`.
- Lint: `bundle exec rubocop` (config inherits `rubocop-eirvandelden`); `lefthook.yml` only syncs remotes. Workflow lint: `actionlint` where installed, else `yamllint`.
- CI workflows: `.github/workflows/test.yml` (job `test`) and `.github/workflows/rubocop.yml` (job `rubocop`), both on `pull_request` to `main`.
- Dependabot: `.github/dependabot.yml` has `bundler` and `github-actions`, weekly, 7-day cooldown.
- GitHub settings, read-only preflight on 2026-12-29: `allow_squash_merge: false`, `allow_auto_merge: false`, no branch protection on `main`, no rulesets. So the repository has no required status check and is not enrolled until Etienne answers.
- The repository is a fork of `theimpossibleastronaut/combustd`; the campaign scope drops forks unless Etienne says otherwise.
- Dependencies to report: none match `0.x`, `rails` or `ruby`; the Gemfile holds `ruby-vips`, `brakeman`, `bundler-audit`, `minitest`, `rake` and `rubocop-eirvandelden`.

### Decisions (2026-12-29)

- 2026-12-29: Etienne chose to enrol the fork `eirvandelden/libamBX`. Required checks for the later settings change: `test` and `rubocop`. The workflow PR comes first; the settings payload is shown and approved after it merges.
- 2026-12-29: Etienne chose to carry a `bundle update rack` commit (3.2.8 to 3.2.9) in this PR, so `bundler-audit` passes. The lock change sits outside the reference Files list.
- The later settings payload also sets `allow_squash_merge: true`, because the workflow merges with `--squash`; it stays unapplied until Etienne approves the payload.
- Between the workflow merge and the settings change, a patch or minor bundler PR shows a red "Dependabot auto-merge" check, because the repository refuses auto-merge. Apply the settings soon after the merge.
- The workflow compares `package-ecosystem` with `github_actions`, the value `fetch-metadata` reports for the `github-actions` key of `dependabot.yml`.
- A merge that `GITHUB_TOKEN` enables does not trigger other workflows, so `push: main` runs of `test` and `rubocop` do not run after an auto-merged bump. The PR checks gate the merge.
- `Gemfile.lock` is also in scope (rack 3.2.9), per the second decision.

## Critique

### Round 1

- Branch protection contradiction → fixed (the worker never creates protection; no required checks means a Question)
- SHA pin mismatch → fixed (full SHA with version comment)
- Actions bumps are a supply-chain risk → fixed (github-actions ecosystem skipped)
- 0.x, rails, ruby and base-image bumps → dismissed: Etienne asked for all minor and patch bumps; the worker reports such dependencies instead
- Grouped PRs report one update type → fixed (grouped PRs skipped)
- PR_URL undefined → fixed (env PR_URL added)
- Required check names and secret-skipping tests → fixed (preflight)
- Squash, review and strict settings → fixed (preflight)
- Scope and settings approval missing → fixed (Scope and Risks sections)
- Ordering undefined → fixed (settings after the workflow PR merges)
- No rollback → fixed (Rollback section)
- Proof cannot complete at delivery → fixed (evidence is lint plus preflight; no Dependabot comment)
- github.actor is weak → fixed (pull_request.user.login gate, no checkout)
