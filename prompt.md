# Integrate the WikiPulse reader into the original repository

You are working for the maintainer of `mariyamsiddiquee45-eng/wikipulse`. Integrate the tested self-hosted edition from `whomeNOme/wikipulse` through a review branch and pull request. The target is the original repository, not the fork. Preserve both histories, authorship, attribution and the original licensing status. Do not deploy, change repository settings, expose secrets, or overwrite a running installation.

## 1. Establish scope before changing anything

Use a new directory. Confirm the active GitHub identity and write permissions. Do not request credentials in chat. If you lack permission, finish local verification and provide the maintainer the commands for pushing the review branch. Run these commands in Bash with `set -euo pipefail`:

```bash
target=mariyamsiddiquee45-eng/wikipulse
source=whomeNOme/wikipulse
release=06456592ea00aa496ac83a2aa0f270af39bb0822
gh api user --jq .login
gh repo view "$target" --json viewerPermission,defaultBranchRef,url
gh repo clone "$target" wikipulse-integration
cd wikipulse-integration
git remote add improved "https://github.com/$source.git"
git fetch --no-tags improved main:refs/remotes/improved/main
git merge-base --is-ancestor "$release" improved/main
git fetch origin main
test -z "$(git status --porcelain)"
base=$(git rev-parse origin/main)
git merge-base "$base" "$release"
git log --graph --oneline --left-right "$base...$release"
git diff --stat "$base...$release"
git diff --name-status "$base...$release"
git switch -c integration/self-hosted-reader "$base"
```

The pinned release includes the code, notebooks, documentation, operations changes and an earlier copy of this handoff. Use these current instructions; remove the obsolete `prompt.md` from the target in the target-specific documentation commit. Inspect `git diff --stat "$release" improved/main` before proceeding. A later code fix needs separate review; do not blindly merge a moving branch. If the release is already an ancestor of `origin/main`, verify the existing integration instead of duplicating it. Stop if histories are unrelated, the pin is missing, or the default branch is no longer `main`.

## 2. Preserve the work and the actual timeline

Merge the existing commits rather than copying directories, replaying commits for appearance, or squashing the project into one snapshot. Use `git merge --no-ff --no-commit "$release"` on the integration branch. Review the staged diff and any conflicts before completing the merge. The fork already reconciled upstream through `5e46cb0d180b91e744845423ff6c9c635be98b93`. Check for any newer work on the original. Keep unrelated upstream changes, including CI and dependency fixes. Resolve by behavior, not a blanket choice of one side. Preserve the new reader instead of restoring removed components. Abort the merge if the intended behavior cannot be determined safely.

Review each group against the diff:

1. **Pipeline and contracts:** collection limits, ranking, classification, label studio, replay, schemas, generated TypeScript and tests. Preserve any new human labels; never substitute automatic proposals.
2. **Forecasts and research:** dated receipts, language and calendar inputs, adaptive LightGBM, abstaining breakout ranker, independent comparisons, model promotion gates, notebooks and the public benchmark roster.
3. **Archive and operations:** keep legacy desktop traffic separate from modern counts. Check retry and storage limits, locks, monitoring, backups, recovery, release auditing and rollback.
4. **Reader:** check the date player, both themes, search, article comparisons, history gaps, watchlists, accuracy and status views. Keep the fixture build separate from publication.
5. **Documentation:** adapt the clone URL to `https://github.com/mariyamsiddiquee45-eng/wikipulse.git`. Credit the integration source at `https://github.com/whomeNOme/wikipulse` instead of describing the original as a fork of itself. Keep measurements, sample dates and limitations together. Do not add a license without permission.

Finish the reviewed merge with `git commit -m 'feat: integrate the self-hosted WikiPulse reader and forecasts'`. Make target-specific documentation, conflict follow-ups and fixes separate, focused commits with their tests. Stage only reviewed files. Use real timestamps when the work happens. If reviews take several days, commit after each completed review; if work finishes in one day, keep that date. Never backdate, forge identities, create empty commits, force-push, reset the original branch, or schedule artificial activity.

## 3. Verify from a clean environment

Use Linux, Python 3.12 with uv, Node.js 24 and npm. With no production data or credentials, run from the integrated checkout:

```bash
uv sync --project pipeline --locked
npm ci --prefix web
(cd pipeline && uv run --locked ruff check . && uv run --locked ruff format --check . && uv run --locked mypy && WIKIPULSE_USE_FIXTURES=1 uv run --locked pytest)
WIKIPULSE_USE_FIXTURES=1 npm run check --prefix web
(cd web && npx playwright install --with-deps chromium firefox webkit && npm run test:e2e)
for script in scripts/*.sh; do bash -n "$script"; done
git diff --check "$base" HEAD
git status --short
```

Review failures and skipped live-only cases. Fix regressions, rerun affected checks and confirm generated contracts are current. Do not silently change lockfiles, disable checks or claim that fixtures verify live traffic. **Integration is the starting point, not the deliverable.** Reproduce the reference work, then research, implement and measure improvements. Keep the faithful integration independently reviewable. Base a second research branch on the verified integration, not on a moving upstream. Never present a copied score as a rerun.

For a host upgrade, provide a separate migration plan, not a deployment. Stop writers and verify a restorable backup before any migration. Preserve the existing private data root, issue ledger, counts, labels, service configuration and secrets. Test only against an isolated copy, never rewrite dated predictions, and retain the previous static release for rollback. Publish only verified static output, not the checkout. Do not install timers or run upload scripts as part of this PR.

## 4. Establish what you have to beat

Use the original reports, `docs/methods.md` and implementation at the pinned revision as the reference. These are recorded development results, not targets to paste into generated reports. Keep tasks separate:

- **Archive:** 119 processed days from 2026-08-29 through 2026-12-25, 861,946 article-day observations, 5,773 spikes and 5,247 groups including singletons. The snapshot has 353 human labels. Some are not eligible for every split. The human LightGBM holdout scored macro-F1 0.3648 versus majority 0.3153, but accuracy **73.97% versus 89.73%**. Improve minority recall without hiding that tradeoff. The AI research trigger task is separate (macro-F1 0.2332); never count proposals as human labels.
- **Same-row count benchmark:** 192 observations per article, 36 articles per cutoff and three horizons. On Wikimedia user traffic (two cutoffs, 216 counts), WikiPulse MAE was 910.5 versus TimesFM 2.5 200M 961.2, Chronos-Bolt tiny 971.6, N-HiTS 1,143.4 and copy-last 1,260.7. On Monash all-agent traffic (six cutoffs, 648 counts), WikiPulse **lost** at 1,347.0 versus TimesFM 1,297.3 and Chronos 1,345.4. WikiPulse WAPE was 33.90% and 27.87% respectively. Investigate why performance changes by traffic source, horizon and volatility. Do not pool these populations.
- **Separate one-day experiment:** 640 titles, 8,953 matched observations; MAE 618.7 versus previous LightGBM 627.5, XGBoost 633.9, CatBoost 639.1 and copy-last 849.6. Nominal 80% intervals covered 80.77%. This is neither the three-horizon contest nor breakout precision.
- **Other work already tried:** seasonal baselines, ETS, GRU, N-BEATS, tree models and ensembles; rolling replay; robust z-scores, Isolation Forest, forecast residuals and fusion; logistic, TF-IDF and MiniLM classification. The watchlist blends median- and last-count-based LightGBM forecasts with recency weighting. It has separate abstaining breakout selection, multilingual, calendar and event inputs. Read `data/reports/lab/` for actual trials, subsets and negative results before proposing duplicates.
- **Live evidence is limited:** the transfer contains three issued dates and three replays. A dated issue is not necessarily fully scored. Never reconstruct a missing historical issue as if published, count replays toward promotion, or infer a live win from these retrospective tables.

## 5. Reproduce inputs, fits and measurements

Use an isolated checkout of the pinned release for the reference run. Repeat on the integration branch before any new model work. Use Linux, Bash with `set -euo pipefail`, GnuPG, `jq`, `uv`, Node 24 and npm. Check available RAM, disk, bandwidth and CPU with the maintainer. Obtain approval for large downloads, extended jobs and third-party services. No paid APIs or remote uploads by default. Log commands, UTC dates, commit, seed, hardware, dependency versions, durations, peak RSS, dataset hashes, cohort sizes and skips outside Git. Keep private artifacts out of CI.

```bash
umask 077
unset WIKIPULSE_USE_FIXTURES WIKIPULSE_REQUIRE_EXPORT WIKIPULSE_VERIFY_LIVE WIKIPULSE_VERIFY_ACCURACY
export WIKIPULSE_DATA_DIR="$PWD/data"
export OMP_NUM_THREADS=2 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1
uv sync --project pipeline --locked --extra lab --extra benchmark
npm ci --prefix web
py="$PWD/pipeline/.venv/bin/python"
wp="$PWD/pipeline/.venv/bin/wikipulse"
```

Use the checkout's own `data/` beside `labels/`: some lab tasks resolve paths from the installed source. Use the installed entry points above throughout; do not let a later base-only sync remove optional packages. Set a real `WIKIPULSE_CONTACT` privately before any live requests. Never reuse someone else's contact.

### Private snapshot: restore before retraining

Request the encrypted `.gpg` file privately from the sender and the key file over a separate secure channel. Have the maintainer set `ARCHIVE` and `KEY` to absolute paths outside the checkout. Never print the key or put it in a prompt, shell history, Git, a release asset or a PR. Verify the digest against a trusted copy of this prompt. Restore only into a new path. The recovery tool also verifies its internal manifest. Do not load untrusted pickle/joblib files: deserialization can execute code.

```bash
: "${ARCHIVE:?Set the encrypted archive path}" "${KEY:?Set the private key file path}"
chmod 600 "$KEY"
printf '%s  %s\n' 57e801cfcdbafef90b58b81d29e63bb42079c9eedd58026655be9ccb819e473d "$ARCHIVE" | sha256sum -c -
ref=$(mktemp -d)
"$py" -m wikipulse.recovery restore "$ARCHIVE" "$ref/data" --secret "$KEY"
test ! -e data
cp -a --reflink=auto "$ref/data" data
for f in data/pulse/ledger/issued-*.json; do
  cmp "$f" "data/pulse/public/original/${f##*/}"
done
jq -r '.[] | select(.mode=="issued") | "\(.originalSha256)  data/pulse/ledger/\(.id).json"' data/pulse/public/index.json | sha256sum -c -
sha256sum labels/labels.csv data/reports/label-research/ai-proposals.jsonl
jq .inputs data/reports/local.json
```

Compare both input hashes to `.inputs`. If upstream added labels, use the pinned checkout for the original baseline and document the changed training set separately. Preserve `$ref/data` untouched for comparisons. It includes the two working databases, selected supporting evidence, research proposals, fitted models, reports, fixed benchmark panels, export and forecast ledger. It omits credentials, machine logs, cache trees, external model downloads and incomplete mirror jobs. Diagnostic details are redacted. It is not a complete server backup. For immediate historical viewing, run the archive reader checks in section 7 on a copy before fitting anything.

### Independent reconstruction

In **another** fresh checkout with section 5's environment and no existing `data/`, reconstruct the inputs even if a snapshot was supplied. If the snapshot is unavailable this becomes the primary path. Do not overlay new results on the frozen reference.

```bash
mkdir -p data/lab
cp notebooks/forward-cohort.json data/lab/
UV_LOCKED=1 scripts/backfill-local.sh 2026-08-29 2026-12-25 400 4
uv sync --project pipeline --locked --extra lab --extra benchmark
"$py" -m wikipulse.panel
"$py" -m wikipulse.forward
"$py" -m wikipulse.signals
"$py" -m wikipulse.entities
"$wp" benchmark-forecast --start 2024-01-01 --end 2024-12-31
```

Check the backfill warnings: it tolerates missing inputs. Audit date gaps, delayed edits, missing observations, title normalization, duplicated rows, input hashes, label joins and sample sizes against the snapshot. Never fill unavailable observations with zero. Use `"$py" -m wikipulse.timeline --through 2026-12-25` in bounded passes per the runbook for rankings; budget legacy downloads separately. Distinguish user counts, all-agent counts and legacy desktop traffic. Treat different samples as new runs. Public APIs cannot restore private review decisions, dated context or genuine prior predictions. If private proposals are missing, mark dependent tasks blocked and request the verified file; do not fabricate replacements or silently present a partial run as complete.

### Refit and score

Run on writable copies, not the immutable reference. Keep each run's reports separately. For the exact comparison start with the restored spike table. In the independent rebuild the backfill already runs feature extraction, detection twice with expanded history, grouping and export. Verify `parquet/features.parquet`, stored spikes and event membership. On a snapshot copy move the inherited `data/models` aside before fitting; keep the reference reports outside the checkout and distinguish regenerated files from inherited ones.

```bash
"$wp" features --start 2026-08-29 --end 2026-12-25
"$wp" train-local
"$py" -m wikipulse.lab anomalies
"$py" -m wikipulse.lab panel
"$py" -m wikipulse.lab forward
"$py" -m wikipulse.followup
"$py" -m wikipulse.challengers
"$py" -m wikipulse.pulse_trial
```

`train-local` fits human logistic and LightGBM candidates, the separate research classifier when proposals exist, and chronological replay models, then regroups and exports. It requires at least 42 days of archive span and enough matched human labels. If labels do not match, diagnose ID and date differences before requesting genuine additional review. Never lower the threshold. Run both additional experiments when verified research inputs are present:

```bash
test -s data/reports/label-research/ai-proposals.jsonl
"$py" -m wikipulse.lab classification
"$py" -m wikipulse.lab semantics
```

Verify `reports/local.json`, `reports/classifier.json`, `reports/lab/`, `reports/challengers.json`, `reports/pulse-trial.json`, fitted artifacts and `export/` under the active data root. Compare per-horizon, per-cutoff and per-traffic-tier scores to the immutable originals. Record actual deltas and causes, including dependency or cohort drift. Require new report timestamps and matching input hashes; copying an inherited report is not an experiment. If one task fails, retain the failure, fix or isolate it and continue independent work.

## 6. Research and outperform the fork

Do not stop at integration or a literature review. Your objective is to beat **both** the pinned WikiPulse implementation and the best credible competitor on the same unseen observations without making self-hosting impractical. A negative result is preferable to a false win.

1. **Research online before choosing models.** Search current primary papers, official repositories, model cards and independent benchmarks on Wikipedia traffic, burst prediction, probabilistic forecasting, long-tail classification and efficient CPU inference. Start with [Wikimedia Analytics](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/), [Monash](https://forecastingdata.org/), [TimesFM](https://github.com/google-research/timesfm) and [Chronos](https://github.com/amazon-science/chronos-forecasting). Find newer competitors independently. Link sources, version, license, training cutoff, known dataset overlap, covariates, hardware and actual relevance. Do not compare numbers from different datasets or assume a pretrained model never saw the targets. Never run arbitrary remote code or transmit private data.
2. **Freeze an evaluation plan before fitting.** Specify eligible titles using past information only, observation latency, issue date, horizons, rolling origins, embargo for overlapping outcomes, validation and calibration windows, primary objective, compute budget and rejection criteria. Treat all existing panels as development data. Reserve later untouched dates and unseen titles, or collect prospective predictions if no clean holdout remains. No tuning on that final block. Retain timestamped inputs and predictions before outcomes. Compare the same context budget first, then separately test longer context. Keep pretrained contamination risks explicit.
3. **Diagnose and implement.** Slice residuals by horizon, traffic, burst onset/decay, missing history, weekday, topic and cold start. Try every feasible family below within the agreed resource budget, plus at least two independently discovered ideas. Start with inexpensive ablations, then run credible finalists at full scale. Document the evidence or constraint for each rejection. Do not merely list suggestions.
   - Compare direct horizon-specific count or quantile objectives, robust losses, recency weighting, event-decay features, seasonal shrinkage and regime-aware ensembles trained only on chronological out-of-fold predictions. Test whether a simple correction helps the sample where TimesFM won.
   - Benchmark newer CPU-capable pretrained forecasters and residual hybrids against pinned baselines. Compare equal-history and extra-information variants separately. Verify licenses and weight hashes. Report memory and time including model loading.
   - Test lag-safe multilingual changes, article links, holiday and event calendars, revision velocity and title/topic context. Require evidence of availability at issue time; ablate every source. Do not use later edits, retrospective article summaries or revised schedules as advance features.
   - Evaluate rolling conformal or quantile intervals by horizon and traffic regime. Compare coverage **and** width or interval score. For breakout calls test ranking losses, calibrated thresholds and abstention against equal-slot baselines. Count every eligible miss, including days with no picks.
   - Improve human classification with error-driven human review, class weighting, calibrated probabilities and unseen-article splits. Evaluate anomaly detection on real reviewed cases as well as planted spikes. Keep weak-label metrics separate.
   - Profile collection, DuckDB queries, export size, mobile loading and keyboard accessibility. Implement measured improvements with regression tests; preserve immutable receipts, privacy, atomic publication and recovery.
4. **Measure fairly.** Save a machine-readable trial table with hypotheses, commit, parameters, seed, time, memory, rows, dropped cases and reason, scores and failure notes. Report MAE, WAPE, RMSE, coverage/width, paired error deltas with uncertainty clustered by time and article, per-origin wins and worst regressions. For breakouts report precision, recall, checked picks, misses, unresolved outcomes and abstention; for classification report macro-F1, per-class support/recall and confusion matrices. Include failed experiments. Few independent dates mean weak evidence even with many rows.
5. **Decide conservatively.** Aim for at least 5% less MAE than both the pinned model and strongest matched competitor on fresh user traffic, with no material subgroup, calibration or runtime regression. Show paired uncertainty; if inconclusive, say so. Keep promising models in shadow mode. Preserve every gate in `pipeline/src/wikipulse/league.py`, including 60 supported issue dates, 1,000 rows, at least 5% error reduction and wins on at least 60% of days, subgroup and recent-regression checks. Never relax gates, modify old forecasts or manufacture issue dates. If no model wins, keep the incumbent and submit reproducible evidence, tested tooling and independently verified product gains.

## 7. Verify the real dashboard and report gaps

First verify the restored historical edition with fixture and production flags unset. Use an unused preview port. Do not serve the private tree.

```bash
export WIKIPULSE_TEST_PORT=4379
npm run build --prefix web
npm run check:links --prefix web
(cd web && WIKIPULSE_VERIFY_ACCURACY=1 npx playwright test --project=chromium e2e/accuracy.spec.ts e2e/operations.spec.ts)
```

These accuracy checks require original advance issues and timeline data. If those are missing, report the missing evidence. Then use an isolated writable copy with a real contact and network permission. `--build-only` does not upload, but it **does** update local data and may write a new issue. Never run it against the preserved reference. Check historical issue hashes again afterward.

```bash
export WIKIPULSE_SITE_URL="http://127.0.0.1:$WIKIPULSE_TEST_PORT"
scripts/publish-daily.sh --build-only
"$py" -m wikipulse.releases verify web/dist
(cd web && WIKIPULSE_VERIFY_LIVE=1 npx playwright test --project=chromium e2e/live-export.spec.ts)
```

If yesterday's ranking is not yet available, keep the historical build separate, retry later and record the watermark. Never fake freshness. Verify a real article against source counts, archive gaps, comparisons, labels, issued vs replayed results, mobile layout, both themes, accessibility and recovery on an isolated test release. Run changed code's tests and repeat the clean fixture gates in a separate checkout. Report each stage as **reproduced**, **changed**, **failed**, **blocked** or **not run**, with exact evidence and next steps. Include a reference/rerun/challenger table, links to research, negative results, resource costs and unresolved risks. Keep sensitive details and row-level artifacts private.

## 8. Submit for review

Return to the original integration checkout and branch. Inspect the final diff, including deletions, executable modes and new binaries. Scan the new history for secrets. Exclude `.env`, databases, generated exports, credentials, caches, weights, local notes and backups. If `origin/main` advanced, integrate it without rewriting history and rerun checks. With authorized access and the PR body prepared, push only the integration branch in this step:

```bash
git push -u origin HEAD:refs/heads/integration/self-hosted-reader
gh pr create --repo "$target" --base main --head integration/self-hosted-reader --title 'Integrate the self-hosted reader, forecasts and release tooling' --body-file "$PR_BODY"
```

Prepare `PR_BODY` as an absolute path to a temporary Markdown file outside the checkout before running the last command. Include source and target SHAs, significant changes, conflict decisions, verification results and skips, model limitations, migration risks and rollback instructions. Return the PR URL and outstanding checks. Leave merging to the maintainer; prefer a merge commit to retain the original commit graph. If repository rules prohibit merge commits, report the restriction instead of bypassing it.

Submit the tested improvements and sanitized experiment report separately through a second authorized review branch targeting the integration branch, or `main` after integration lands. Do not overwrite the integration PR. Return both links or the exact remaining local steps. Explicitly state which competitors, if any, were beaten, on which data, by how much and at what cost. Never claim production superiority from retrospective tests.
