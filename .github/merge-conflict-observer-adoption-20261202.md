# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/hermes-lfm2-lab` on `main`, starting from commit
`84191d4cdb09bde28abbad3a691a5db962f4a959` (tree `e162039b483d13592a38868b9df1514755e6027b`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This is a scoped repository-infrastructure adoption plan, not a model-training, runtime-promotion or track-completion claim. The health target remains at least 9.5/10; current model/project health is not assessed here. Existing plans, registry status and source/data/adapter ownership remain authoritative. Active PR #10 owns the shared-pipeline scripts and Conductor index/registry; this addition uses two new .github paths and preserves those owners and PRs #5/#9. No training/evaluation phase is started and no model, data, memory or quality claim is advanced.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #10 (`b4f071d4c1ae`), #9 (`70858416b2dc`), #5 (`dec7b6844de8`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The existing hub track-consistency checker passes against this source. Full hub readiness requires the configured hub/nested source, MLX and retained runtime/evaluation evidence; it was not executed or substituted by the source checker. Model dry-run/smoke, hardware, model-quality and measured health evidence remain unqualified. Existing required checks and hub readiness remain before integration/phase closeout as applicable. No runtime/model publication or receiving-main operation is claimed.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/CONTRIBUTING.md)

[CONDUCTOR.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/CONDUCTOR.md)

[conductor/workflow.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/conductor/workflow.md)

[conductor/tracks.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/conductor/tracks.md)

[conductor/contracts.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/conductor/contracts.md)

[.github/pull_request_template.md](https://github.com/edithatogo/hermes-lfm2-lab/blob/84191d4cdb09bde28abbad3a691a5db962f4a959/.github/pull_request_template.md)
