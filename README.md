# runners-git

Runs the heavy Playwright E2E suite of the private
[`pNiquitao`](https://github.com/Ben-Gonzalez-97/pNiquitao) repository on **GitHub-hosted
runners** and reports the result against its lab environment.

This repository is public on purpose:

- public repositories get free standard GitHub-hosted runner minutes, which works around
  the exhausted Actions minutes on the private repository;
- the workflow and its documentation stay public without exposing the private code;
- the runner is ephemeral and never executes code from forks.

## Architecture

```text
GitHub (public repo)                 GitHub-hosted runner (ubuntu-latest, ephemeral)
+-------------------------+          +---------------------------------------------+
| runners-git             |          | gate: read latest pNiquitao/develop SHA (SSH) |
|  .github/workflows/     |   job    |       skip if that SHA is already tested    |
|    e2e-heavy.yml  ------+--------->| e2e: 1. sparse checkout of pNiquitao/e2e     |
+-------------------------+          |      2. pnpm install + Playwright Chromium  |
                                     |      3. bash e2e/scripts/nightly.sh run     |
                                     |      4. sanitized summary + artifact        |
                                     +----------------------+----------------------+
                                                            | HTTPS
                                                            v
                                                   Niquitao lab environment
```

The checkout uses `sparse-checkout` for `e2e` and `docs/qa`: only those working trees are
materialized. The per-role lab accounts the role-matrix and transaction-audit specs need
come from the `E2E_USER_<ROLE>` / `E2E_PASSWORD_<ROLE>` secrets; `docs/qa/CREDENCIALES.md`
lists the accounts but no passwords.
Full git history is still fetched because `nightly.sh` needs `origin/develop`, product-path
diffs and `git archive origin/develop e2e`.

## Workflow

| Workflow | Trigger | What it runs |
|----------|---------|--------------|
| `E2E heavy (pNiquitao lab)` | The lab dispatches it at 23:00 VET through the Actions API (`gate=true`); a fallback `schedule` at 01:30 VET covers a missing dispatch; `workflow_dispatch` for manual runs | `e2e/scripts/nightly.sh run`: deploy check, functional web -> mobile -> pwa, stress web -> mobile -> pwa, observability, summary and artifacts |

Inputs:

| Input | Default | Meaning |
|-------|---------|---------|
| `suite` | `nightly` | `nightly`, `functional`, `stress`, `all-surfaces` or `smoke`; a manual dispatch bypasses the gate |
| `ref` | `develop` | `pNiquitao` ref to test; `nightly` always tests `develop` (the branch the lab deploys) and rejects other refs |
| `force` | `false` | `nightly` only: skip the product-merge gate |
| `gate` | `false` | External trigger: run the SHA gate and write the tested marker. The lab sends `true`; only `suite=nightly` on `ref=develop` marks a SHA |

> `nightly.sh run` also waits for the lab deployment to match `develop` (30 min by default)
> and exits `2` (`FAILED-INFRA`) otherwise. Deploy the lab first, or run
> `suite: functional|stress|smoke` to skip that precondition.

## Required secrets

Create these in **Settings -> Secrets and variables -> Actions**:

| Secret | Required | Purpose |
|--------|----------|---------|
| `PNIQUITAO_DEPLOY_KEY` | yes | OpenSSH private key whose public half is a **read-only deploy key** on `Ben-Gonzalez-97/pNiquitao` |
| `E2E_BASE_URL` | yes | Lab origin (for example `https://lab.example`) |
| `E2E_USER_GERENTE` / `E2E_PASSWORD_GERENTE` | yes | Lab manager credentials |
| `E2E_USER_OPERADOR` / `E2E_PASSWORD_OPERADOR` | yes | Operator role |
| `E2E_USER_CLIENTE` / `E2E_PASSWORD_CLIENTE` | yes | Client role |
| `E2E_USER_DESARROLLADOR` / `E2E_PASSWORD_DESARROLLADOR` | yes | Developer role |
| `E2E_USER_AUDITOR` / `E2E_PASSWORD_AUDITOR` | yes | Auditor role |
| `E2E_USER_PAGADOR` / `E2E_PASSWORD_PAGADOR` | yes | Payer role |
| `E2E_OBS_LOGS_URL`, `E2E_OBS_USER`, `E2E_OBS_PASSWORD` | no | VictoriaLogs observability |
| `E2E_GLITCHTIP_URL`, `E2E_GLITCHTIP_EMAIL`, `E2E_GLITCHTIP_PASSWORD` | no | GlitchTip observability |
| `E2E_ARTIFACTS_SSH_PUBLIC_KEY` | no | OpenSSH **public** key used by `age` to encrypt the GitHub copy of the raw artifacts (not sensitive) |
| `E2E_ARTIFACTS_SSH_KEY` | no | Private key whose public half is restricted to the `receive` command on the lab (lab copy) |
| `E2E_ARTIFACTS_TARGET` | no | SSH target for the lab copy, for example `deploy@203.0.113.10` |
| `E2E_ARTIFACTS_KNOWN_HOSTS` | no | Pinned lab host key for that target, so the runner never learns it on first use |

The lab is expected to be always up; no wake Lambda is configured. If it is down,
`nightly.sh` fails with `FAILED-INFRA` instead of waking it.

## Trigger a run

```bash
gh workflow run e2e-heavy.yml -f suite=nightly
gh workflow run e2e-heavy.yml -f suite=smoke
gh run watch
```

## Nightly launcher on the lab

`on: schedule` is best-effort: GitHub documents delays under load, and this workflow was
observed starting 7h40m late. The lab (always up) therefore owns the exact hour:

- A `crontab` entry on the lab runs at `0 3 * * *` UTC = 23:00 `America/Caracas`:
  `/home/deploy/bin/runners-git-nightly`.
- It POSTs `workflow_dispatch` with `suite=nightly` and `gate=true` using a fine-grained
  PAT stored at `~/.config/runners-git/token` (mode 600) with **Actions: write** on this
  repository only.
- The fallback cron `30 5 * * *` (01:30 VET) covers a missing dispatch: the gate finds
  the SHA already marked and skips the heavy job.
- The gate drops any scheduled delivery that arrives at or after `06:00` UTC and logs the
  reason: GitHub's scheduler has been observed running this cron more than seven hours
  late, which would start the suite in the middle of the working day.

The launcher appends one line per dispatch to `~/runners-git-nightly.log` on the lab. A
missing or expired token is logged there and the fallback cron takes over.

It takes an optional suite argument, which is the cheap way to check the token and the
dispatch path without running the full suite during the day:

```bash
/home/deploy/bin/runners-git-nightly smoke
```

## Run on new merges

GitHub cannot trigger a workflow in this repository from a push in another repository.
A sender workflow in `pNiquitao` would need its own Actions minutes, which are exhausted.
Instead, the nightly run (lab dispatch or fallback cron) checks whether there is something
new to test:

1. The `gate` job reads the latest `pNiquitao/develop` SHA over SSH with the read-only deploy key.
2. It looks up the Actions cache key `pni-tested-<sha>`.
3. If the key exists, the heavy job is skipped (that exact commit was already tested).
4. If it does not exist, the heavy job runs and, after the suite actually executed
   (exit `0` or `1`), saves the marker. Only `suite=nightly` on `ref=develop` marks a SHA,
   so a gated smoke test cannot hide an untested commit.

So the nightly runs at 23:00 Venezuela time and covers every commit merged during the
day in a single run. A commit is tested at most once automatically. A
`workflow_dispatch` without `gate=true` bypasses the gate, so you can force a run at any
moment.

A failed suite (exit `1`) is also marked as processed to avoid repeating the same
failure every night; use `workflow_dispatch` to retry it manually. A run that never
reached the suite (checkout, `pnpm install`, Playwright setup) and a `FAILED-INFRA`
result (exit `2`: lab down or deploy behind `develop`) are **not** marked, so the next
nightly retries them instead of silently skipping an untested commit.

If you later want exact push-triggered runs, add a `repository_dispatch` sender in
`pNiquitao`; that small workflow consumes private Actions minutes, so it is not used here.

## Known limits

- **6-hour job cap.** GitHub-hosted jobs are hard-capped at 6 hours. The suite takes
  about 1:10, so it fits comfortably; if it ever grows, run `suite: functional` and
  `suite: stress` as two separate manual runs.
- **Lab reachability.** GitHub-hosted runners use dynamic public IPs. If the lab has an
  IP allowlist, the run will fail; `suite: smoke` is the fastest way to check.
- **Lab deploy precondition.** `nightly` requires the lab deployment to match `develop`;
  otherwise it waits 30 minutes and exits `FAILED-INFRA`.
- **Scheduled workflows** are disabled after 60 days without repository activity.
- **The fallback cron is best-effort.** The fallback `schedule` is `30 5 * * *` UTC
  (01:30 VET) and GitHub may delay or drop it; that is why the lab owns the exact 23:00
  dispatch. The gate keeps a late fallback harmless (a late run still tests the same
  commit once).
- **Runtime versions follow pNiquitao.** The workflow reads `engines.node` from
  `pNiquitao/e2e/package.json` and installs that major, so a bump there does not need a
  change here. `pnpm` stays pinned to `11.5.3`, matching that file's `packageManager`.
- **Concurrency.** The `e2e-lab` group serializes the heavy job: a manual run never
  overlaps the nightly.

## Artifacts and public visibility

Workflow logs and step summaries in a public repository are public. Raw Playwright output
never reaches GitHub in the clear. Three copies exist:

| Location | Contents | Retention |
|----------|----------|-----------|
| Lab `~/runners-git-artifacts/<run_id>/` | `artifacts/`, `corridas/` and `test-results/` (logs, metrics, traces, videos, screenshots), plaintext | `ARTIFACTS_RETENTION_DAYS` days (default 7), pruned by the receiver |
| GitHub `e2e-raw-<run_id>` | The same bundle encrypted with `age` to `E2E_ARTIFACTS_SSH_PUBLIC_KEY` | `E2E_RAW_RETENTION_DAYS` days (default 7) |
| GitHub `e2e-summary-<run_id>` | Nightly report with the lab, VictoriaLogs and GlitchTip origins replaced by `<lab>`, `<lab-obs>` and `<glitchtip>` | `E2E_SUMMARY_RETENTION_DAYS` days (default 7) |

The lab copy travels over SSH with a key whose `authorized_keys` entry is
`command="/home/deploy/bin/runners-git-receive",restrict`: it can only stream a tar into
that directory, cannot open a shell and cannot read anything else. The receiver accepts
only `receive <numeric run id>`, extracts with `--no-same-owner` and deletes bundles older
than `ARTIFACTS_RETENTION_DAYS` days (default 7).

Retention is configuration, not code:

- GitHub copies: Actions variables `E2E_RAW_RETENTION_DAYS` and
  `E2E_SUMMARY_RETENTION_DAYS` (**Settings -> Secrets and variables -> Actions ->
  Variables**), integer days; both fall back to 7 when unset.
- Lab copy: `ARTIFACTS_RETENTION_DAYS` in `/home/deploy/.config/runners-git/env` on the
  lab (an SSH forced command gets no environment, so the receiver reads that file),
  days, default 7.

The receiver and the nightly launcher run on the lab from `/home/deploy/bin/` and are
versioned here byte-for-byte under `lab/bin/`. Edit them here and redeploy:

```bash
scp -i ~/.ssh/<key> lab/bin/runners-git-receive lab/bin/runners-git-nightly deploy@<lab>:bin/
ssh -i ~/.ssh/<key> deploy@<lab> 'chmod 700 ~/bin/runners-git-receive ~/bin/runners-git-nightly'
```

If the lab is ever hot-fixed directly, back-port the exact bytes into `lab/bin/` so the
deploy diff stays real.

Inspect a run on the lab:

```bash
ssh deploy@<lab> 'ls -la ~/runners-git-artifacts/'
ssh deploy@<lab> 'cat ~/runners-git-artifacts/<run_id>/artifacts/nightly-*/nightly.log'
```

The encrypted offsite copy is safe to publish because the private half of the `age` key
never leaves the operator, even though a failed login trace can contain the typed lab
password. Decrypt it locally:

```bash
gh run download <run_id> --repo Ben-Gonzalez-97/runners-git -n e2e-raw-<run_id>
age -d -i ~/.ssh/runners-git-e2e-artifacts -o e2e-artifacts.tar.gz e2e-artifacts-<run_id>.tar.gz.age
tar -xzf e2e-artifacts.tar.gz
```

If the lab secrets are not set, the workflow skips that copy with a warning and still
uploads the sanitized summary. Upload failures never fail a green run.

## Failure notifications

GitHub emails the user who last edited the `cron` line when a scheduled workflow fails.
Check **Settings -> Notifications -> Actions** and enable notifications for failed
workflows. The email links to the run, whose summary and `e2e-raw-<run_id>` artifact are
everything needed to debug the failure.

## Security

- There is no `pull_request` or `pull_request_target` trigger: fork code never runs with
  secrets.
- `PNIQUITAO_DEPLOY_KEY` is an SSH key whose public half is a **read-only deploy key** on
  `pNiquitao` only: it cannot push, cannot read other repositories and does not expire.
  Remove it from the repository settings to revoke it.
- `E2E_ARTIFACTS_SSH_KEY` is restricted on the lab by an `authorized_keys` forced command:
  it can only stream a tar into `~/runners-git-artifacts/`, with no shell.
- In **Settings -> Actions -> General -> Fork pull request workflows**, require approval
  for all outside collaborators.
- Never print secret values in workflow steps.
- Raw Playwright traces leave the runner only inside the `age` bundle (GitHub) or over
  SSH to the lab; never unencrypted on GitHub, because traces can contain values typed
  into login forms.
