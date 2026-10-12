# djini-pipeline-example

A ready-to-run example repository showing how to run a **djini** mobile security
scan inside a GitHub Actions pipeline: build the app → upload to djini → wait for
the scan → surface findings in the PR (GitHub Code Scanning) → attach the report →
**fail the build when findings exceed a threshold**.

This repo is **runnable as-is** and ships **two pipelines**, each with a bundled
lab app:

| Pipeline | Workflow | Lab app | Binary |
|----------|----------|---------|--------|
| **Android** | `djini-android.yml` | [`sample-app-android/`](sample-app-android/) (Gradle) | prebuilt APK by default¹ |
| **iOS** | `djini-ios.yml` | [`sample-app-ios/`](sample-app-ios/) (Objective-C "Linkliar") | prebuilt IPA² |

Both are **manual** (run from the **Actions** tab → *Run workflow*) — uncomment the
`push`/`pull_request` triggers to gate PRs automatically. To adopt one for your own
project, point its build step at your app (the only contract is that it hands the
scan a single `.apk` / `.aab` / `.ipa`).

¹ To keep the demo fast, the Android workflow uses the committed prebuilt APK; a
commented-out Gradle block builds `sample-app-android/` from source instead.
² Building an `.ipa` in CI needs Apple signing secrets, which a demo shouldn't
require — so the iOS workflow uses the committed prebuilt IPA and scans the
Objective-C source. Swap in a `macos-latest` `xcodebuild` job to build for real
(see the workflow header).

It uses the same public API as the `example.sh` script you can download from your
djini **Settings → Pipeline integration** page — just wired for CI, with a
severity gate, SARIF upload, build artifacts, and a GitHub job summary.

```
.
├── .github/
│   ├── workflows/
│   │   ├── djini-android.yml    # Android pipeline
│   │   └── djini-ios.yml        # iOS pipeline
│   └── scripts/djini-scan.sh    # the scan runner (curl + jq), shared
├── sample-app-android/         # bundled Android lab (Gradle) + prebuilt APK
├── sample-app-ios/             # bundled iOS lab (Objective-C) + prebuilt IPA
└── README.md
```

## What it does

1. **Build** your app into a single artifact (`.apk` / `.aab` / `.ipa`) — `full` scans only;
   `quick-source` scans the repository itself.
2. **Upload** it to djini — `POST /api/dashboard/upload` (`quick-source`: `POST
   /api/dashboard/scans/clone-source` with the repository URL + commit instead).
3. **Start** the scan — `POST /api/dashboard/scans/<project>/process` (and, optionally, `.../deep-scan`);
   `quick-source`: `POST /api/dashboard/scans/<project>/source-scan`.
4. **Poll** until it finishes — `GET /api/dashboard/scans/<project>/status`.
5. **Pull findings** — `GET /api/dashboard/scans/<project>/findings` (JSON severity counts).
6. **Download SARIF** — `GET /api/dashboard/scans/<project>/sarif` — and upload it to
   **GitHub Code Scanning** so findings show up as PR annotations and in the Security tab.
7. **Download** the PDF report and upload it (plus findings JSON + SARIF) as a build artifact.
   `quick-source` also downloads the **SBOM** — `GET /api/dashboard/scans/<project>/source-scan/sbom?download=true`
   (CycloneDX 1.5) — into the same artifact.
8. **Gate** the build: exit non-zero when findings meet/exceed `--fail-on`.
9. `quick-source` only: **list the fixes** — `GET /api/dashboard/scans/<project>/source-scan/fixes` —
   the proposed edits and the issues + pull requests djini opened (see below).

Every request authenticates with a bearer **API key**, so nothing here needs your
console login.

## Setup (one-time)

1. **Create a djini API key** — djini → **Settings → API key**.
2. **Configure the repo** — *Settings → Secrets and variables → Actions*:
   | Name | Kind | Value |
   |------|------|-------|
   | `DJINI_API_KEY` | **Secret** | your djini API key (`sk-…`) |
   | `DJINI_BASE_URL` | **Variable** | your djini URL, e.g. `https://app.djini.ai` |

   The URL isn't sensitive, so it's a repo **variable** (stays readable in the run
   logs); only the API key is a secret. From the CLI:
   ```bash
   gh secret   set DJINI_API_KEY  --body 'sk-...'
   gh variable set DJINI_BASE_URL --body 'https://app.djini.ai'
   ```
That's it — go to the **Actions** tab, pick **djini security scan (Android)** or
**(iOS)**, and hit **Run workflow**.

**To scan your own app instead:** in the matching workflow
([`djini-android.yml`](.github/workflows/djini-android.yml) /
[`djini-ios.yml`](.github/workflows/djini-ios.yml)) replace the build step so
`steps.build.outputs.artifact` points at your built file, and delete the bundled
`sample-app-android/` / `sample-app-ios/` you don't need.

> **Adding this to an existing repo instead of using this template?** Copy the
> workflow you want and `.github/scripts/djini-scan.sh` into the same paths in
> your repo, then do steps 1–2 above.

## Quick source scan vs. full scan

The workflow has a `scan_type` picker (in **Run workflow**, or edit its default):

| `scan_type` | What runs | Speed | Best for |
|-------------|-----------|-------|----------|
| `quick-source` *(default)* | djini's **AI source scan** — a MASVS/MASWE swarm over your **source** (no decompile, no device) | fast | every PR / merge gate |
| `full` | the full binary scan (decompile + static + dynamic) of the built app | slow | release / nightly |

On `push`/`pull_request` (no inputs) the default `quick-source` applies. Under the
hood the script picks the mode from its flags: `--repo-url <url> --ref <sha>` makes
djini clone **this repository at the commit being built** and run the source scan;
`--source <dir>` uploads a checked-out tree instead; omit both for the full binary
scan. `--deep-scan` only applies to `full`.

`quick-source` needs no build at all — djini works from the repository. The bundled
workflows still provide the APK/IPA for `full` runs.

### Fix pull requests and issues (quick-source)

Every finding of the source scan comes with a **proposed code fix**, shown as a diff
on the scan page. When the repository is scanned by URL (the default above) **and the
[djini GitHub App](https://github.com/apps/djini-ai-scanner) is installed on it**, djini also:

- opens **one GitHub issue per finding** (or per small group of related findings) with
  severity, CWE, locations and remediation, and
- opens **one pull request per finding/group** whose description says `Fixes #<issue>`,
  so merging the PR closes the issue. Each PR touches only its own files and merges on
  its own.

Install the app once per repository from
[github.com/apps/djini-ai-scanner](https://github.com/apps/djini-ai-scanner) (djini also
shows the install link on the scan page when it is missing). The app does **not**
start scans itself — it only clones the repo, pushes `djini/…` fix branches and opens
issues/PRs. Scans are still started by this workflow (or manually in djini), so you
need both. It never pushes to the default branch or merges anything. **Private repositories** are cloned through the app, so no personal
token has to be stored anywhere.

| Event | What djini opens |
|-------|------------------|
| `push` to a branch / `workflow_dispatch` | issues **and** fix pull requests against the default branch |
| `pull_request` | issues only (`--no-pull-requests`) — a feature-branch scan should not open fix PRs against `main` |

djini's own fix PRs (branches `djini/…`, opened by a `[bot]` account) are skipped by
the job's `if:` guard. They come from the GitHub App rather than `GITHUB_TOKEN`, so
GitHub does fire `pull_request` for them. Without the guard, every fix PR would
trigger another scan.

Flags: `--no-pull-requests` / `--no-issues` turn either off for a run. The job summary
lists the PRs and issues djini opened, and the step outputs `pull_requests`, `issues`
and `fix_edits` carry the counts. Without the app (or with `--source <dir>`) the fixes
are still there as a downloadable patch on the scan page. The old `create_issues`
input (issues opened by this workflow with `gh`) remains as a fallback for setups
without the app — don't enable both or you get duplicate issues.

### Dependency scan (SBOM)

Every `quick-source` scan also inventories the app's dependencies (`build.gradle(.kts)`,
`libs.versions.toml`, `gradle.lockfile`, `Podfile.lock`, `Package.resolved`,
`pubspec.lock`, `package-lock.json`) and checks each pinned version against
[OSV.dev](https://osv.dev). Vulnerable dependencies become regular findings
(MASWE-0044, *Dependencies with Known Vulnerabilities*), so they appear in SARIF and
count towards `--fail-on`. The job summary shows a **Dependencies (SBOM)** line, and
the CycloneDX 1.5 file is saved as `djini-sbom.cdx.json` in the `djini-report` artifact
(`--sbom <file>` to change the path). Projects without a supported manifest simply get
no SBOM. CocoaPods components are listed but not looked up on OSV.

### AI source scan needs your own model (BYOK)

The `quick-source` AI source scan is **BYOK-only** — it runs on **your own
OpenAI-compatible model**, not a djini-hosted one. If none is configured the scan
trigger returns `400 { "code": "byok_required" }` and the build fails with a clear
message. You have two options:

- **Prerequisite (once):** in djini → **Settings → BYOK → OpenAI Compatible**, add a
  base URL, API key and model. Nothing else to set in CI.
- **Configure from CI:** set these three (base URL + model as **Variables**, key as a
  **Secret**) and the script registers the model on the API key's account before each
  source scan:

  | Name | Kind | Example |
  |------|------|---------|
  | `DJINI_SOURCE_LLM_BASE_URL` | Variable | `https://openrouter.ai/api/v1` |
  | `DJINI_SOURCE_LLM_KEY` | Secret | `sk-or-…` |
  | `DJINI_SOURCE_LLM_MODEL` | Variable | `qwen/qwen3.8-flash` |

  On the CLI these map to `--source-llm-base-url` / `--source-llm-key` /
  `--source-llm-model` (or the `SOURCE_LLM_*` env vars). The key is **required**
  whenever the base URL / model are set — a blank key would overwrite a working BYOK
  key on the account, so the script refuses to run. For a keyless endpoint set it to
  the literal `not-needed`. `full` scans don't need any of this.

## Tuning the gate

`--fail-on` decides what blocks a merge (a build fails if **any** finding at or
above that severity exists):

| `--fail-on` | Build fails when there is a finding of severity… |
|-------------|--------------------------------------------------|
| `critical`  | Critical |
| `high` *(default)* | Critical or High |
| `medium`    | Critical, High, or Medium |
| `low`       | any severity except Informational |
| `none`      | never fails — report-only mode |

Set it per-run from the **Run workflow** button (`workflow_dispatch`), or change
the default in the workflow. Add `--deep-scan` for a slower, deeper analysis.

## GitHub Code Scanning

The workflow uploads the merged SARIF via `github/codeql-action/upload-sarif`, so
djini findings appear inline on PRs and under **Security → Code scanning**. This
needs `security-events: write` permission (already set on the job) and works on
pushes and same-repo PRs. Uploads from **forked** PRs are blocked by GitHub — the
severity gate and the PDF/JSON artifacts still work there.

## Running the script by hand

The runner works outside CI too — useful for testing before you commit:

```bash
export API_KEY=sk-...                   # or pass --api-key
.github/scripts/djini-scan.sh \
  --file build/app-release.apk \
  --base-url https://app.djini.ai \
  --fail-on high
```

Run `.github/scripts/djini-scan.sh --help` for all flags. Requires `curl` and `jq`.

## Step outputs

The `Run djini scan` step exposes these outputs (usable in later steps, e.g. to
comment on a PR): `project`, `app_name`, `status`, `critical`, `high`, `medium`,
`low`, `informational`, `total`, `report`, `sarif`; for `quick-source` also
`fix_edits`, `pull_requests`, `issues`, `sbom`, `sbom_components`, `sbom_vulnerable`.

## Notes

- **iOS**: build/export the `.ipa` on a `macos-latest` job, upload it as an
  artifact, then download it in an `ubuntu-latest` job that runs the scan (the
  scan step itself only needs `curl` + `jq`).
- **Self-hosted djini with a private CA**: add `--skip-tls-verify` to the script
  invocation (do **not** use this against a public instance).
- **Scan duration**: standard scans usually finish in minutes; deep scans take
  longer. Tune `--interval` (poll cadence) and `--timeout` (give-up limit) to fit.
