# Strong and Hevy CSV Lift Tracking

This project ingests workout CSV exports from Strong or Hevy, stores deduplicated set history in SQLite, and generates exercise progress charts as HTML files.

## Why this workflow
The pipeline assumes manual export from the workout app and automates ingestion, deduplication, and chart generation after that.

## Setup
1. Create and activate a virtual environment.
2. Install dependencies and the project in editable mode.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

Why no `PYTHONPATH=src`: editable install (`pip install -e .`) registers `lifting_data` directly in your venv.

## Commands
Initialize database:

```bash
python3 -m lifting_data.cli --db data/lifts.db init-db
```

Ingest a Strong or Hevy CSV export (format is detected from its headers):

```bash
python3 -m lifting_data.cli --db data/lifts.db ingest --csv path/to/workout-export.csv
```

Override detection when troubleshooting:

```bash
python3 -m lifting_data.cli --db data/lifts.db ingest \
  --format hevy \
  --csv path/to/hevy-export.csv
```

## One-time Strong to Hevy migration

The source [strong_workouts.csv](strong_workouts.csv) stores pounds in Strong's unitless `Weight` column, while Hevy is interpreting those values as kilograms. The validated migration copy is [output/strong_workouts_for_hevy.csv](output/strong_workouts_for_hevy.csv); it converts only populated weights using $kg = lb \times 0.45359237$.

Validation facts:

- Source rows: 3,136
- Source SHA-256: `1dd0022553d1b9d814c7c45b7c4c92461def6b4412364c34cc74f04a183b657e`
- Migration SHA-256: `9dba01107f0e4bcf865986e7453b1bb6c2994ce53efa9c3e58012645a6b152de`
- Non-weight field mismatches: 0
- Example: 60 lb became 27.2155422 kg

Import the migration copy once using Hevy's **Import Strong CSV** workflow. Verify representative lifts in Hevy before continuing; revert that import if they are wrong.

After migration, export all workouts from Hevy and initialize a clean database:

```bash
cp data/lifts.db data/lifts.pre-hevy.db  # when an existing database is present
python3 -m lifting_data.cli --db data/hevy-lifts.db init-db
python3 -m lifting_data.cli --db data/hevy-lifts.db ingest \
  --format hevy \
  --csv path/to/first-hevy-export.csv
```

Use that Hevy database for future cumulative exports. Charts and stored derived metrics use pounds, matching this project's original Strong history. A `weight_lbs` Hevy export is preserved, while a `weight_kg` Hevy export is converted to pounds automatically.

### Recovering from the earlier kilogram import

If a Hevy `weight_lbs` export was ingested by a release that converted it to kilograms, the database contains incorrect weights and dedupe keys. Back it up, deploy the corrected release, and rebuild from a full Hevy export rather than importing over the bad rows:

```bash
mv data/lifts.db data/lifts.pre-hevy-unit-fix.db
python3 -m lifting_data.cli --db data/lifts.db init-db
python3 -m lifting_data.cli --db data/lifts.db ingest \
  --format hevy \
  --csv workout_data.csv
python3 -m lifting_data.cli --db data/lifts.db plot-all \
  --output output/index.html
```

The full Hevy export already contains the history migrated from Strong, so the rebuilt database must not be preloaded with the old Strong CSV.

List ingested exercises:

```bash
python3 -m lifting_data.cli --db data/lifts.db list-exercises
```

Generate an exercise chart:

```bash
python3 -m lifting_data.cli --db data/lifts.db plot --exercise "Bench Press" --output output/bench-press.html
```

Use date range filters:

```bash
python3 -m lifting_data.cli --db data/lifts.db plot --exercise "Bench Press" --start 2026-01-01 --end 2026-12-31 --output output/bench-press-2026.html
```

## Progress dashboard and next-workout coach

`plot-all` builds a phone-friendly dashboard with four tabs:

- **Next** — for each workout (Upper One, Lower Two, …), the recommended weight × reps for every exercise, with the reason. The workout that followed your last one the previous time is marked "up next". Workouts with Hevy's default names ("Morning workout ☀️") are not plans and are left out.
- **Progress** — every exercise trained in the last 60 days, with a 12-week trend line, 4- and 12-week change, and a status: Progressing, Holding, Stalled, Regressing, or Returning. Problems are listed first; older exercises are under "Archived".
- **Exercise** — estimated 1RM trend with PRs, total reps at the working weight (shows rep gains at a fixed weight), rep records (best weight for 1+/3+/5+/8+/10+/12+ reps), and recent sessions with RPE.
- **Volume** — hard sets per muscle per week compared with an approximate productive range.

Print the next session in the terminal:

```bash
python3 -m lifting_data.cli --db data/lifts.db next-workout            # predicted next workout
python3 -m lifting_data.cli --db data/lifts.db next-workout --workout "Upper One"
python3 -m lifting_data.cli --db data/lifts.db rep-ranges              # inferred ranges and steps
```

### How recommendations work (double progression)

1. **Working sets** are the hardest weight you did for 2+ sets. Warm-up sets, drop sets, heavy singles and lighter ramp-up sets don't count.
2. **Rep range** is inferred from history: the reps you reached before each weight increase set the top; where you landed after the jump sets the bottom. Exercises with fewer than four sessions default to 8–12.
3. **Next session:**
   - every set at the top of the range → add weight (5 lb, or the next weight you've used on odd-step cable stacks). The rep targets at the new weight come from your own history: how many reps you typically lose per 10% added (per exercise once it has 3+ jumps, otherwise your median across all lifts), plus any reps left in reserve last time by RPE. A small jump on an easy set keeps your reps; a big jump costs more. Targets stay within the rep range;
   - otherwise → same weight, one more rep on the weakest set (every set, if the last session's RPE was 8 or lower);
   - below the range two sessions running without improving → drop back one step;
   - no rep gains in 3 sessions at the same weight → deload ~10%;
   - 14+ days since you last did it → ease back in at ~90%.
4. **Assisted** exercises are inverted: less assistance is progress.

Override any of this with `--config progression.toml` (see `progression.example.toml`).

## One-command pipeline

```bash
./scripts/run_pipeline.sh path/to/strong-export.csv "Bench Press" output/bench-press.html
```

## Container build and GHCR push

Build an image locally:

```bash
make image-build
```

Use Podman instead of Docker:

```bash
make image-build CONTAINER_RUNTIME=podman
```

Run a pre-push smoke test inside the built container:

```bash
make image-smoke TAG=localtest IMAGE_REPO=ghcr.io/<your-github-user>/lifting-data CONTAINER_RUNTIME=podman
```

Build and push with an explicit tag:

```bash
make image-publish TAG=2026-05-19-1 IMAGE_REPO=ghcr.io/<your-github-user>/lifting-data CONTAINER_RUNTIME=podman
```

Run the CLI inside the container (example: initialize DB in a mounted data dir):

```bash
podman run --rm -v "$PWD/data:/app/data" ghcr.io/<your-github-user>/lifting-data:2026-05-19-1 --db /app/data/lifts.db init-db
```

If Podman is on your remote host (`<your-build-host-ip>`), run build/test/push there:

```bash
ssh <your-build-host-ip> 'cd /path/to/lifting-data && make image-build TAG=2026-05-19-1 IMAGE_REPO=ghcr.io/<your-github-user>/lifting-data CONTAINER_RUNTIME=podman && make image-smoke TAG=2026-05-19-1 IMAGE_REPO=ghcr.io/<your-github-user>/lifting-data CONTAINER_RUNTIME=podman && make image-publish TAG=2026-05-19-1 IMAGE_REPO=ghcr.io/<your-github-user>/lifting-data CONTAINER_RUNTIME=podman'
```

## GitHub Actions image publish on tag

This repo includes a workflow that runs on every pushed tag and publishes to GHCR. Tags are plain semantic versions without a `v` prefix (for example `0.3.0`).

Workflow file:

`/.github/workflows/publish-image-on-tag.yml`

Required GitHub repository settings:

- Workflow permissions must allow `packages: write`.
- No custom registry secrets are required for GHCR publish in the workflow.

Release flow:

```bash
git tag 0.3.0
git push origin 0.3.0
```

Published image tags:

- `ghcr.io/<your-github-user>/lifting-data:0.3.0`
- `ghcr.io/<your-github-user>/lifting-data:latest`

## Automation options
- Local scheduler: run `scripts/run_pipeline.sh` via cron after you export a CSV from your iPhone.
- Homelab (Talos): run this in a container and expose generated HTML via a simple web server.
- iPhone Shortcut: optional manual trigger to upload exported CSV to your host, then run ingest/plot.

## Gmail ingestion automation

This option keeps the workout export manual in the phone app, then automates everything after the email send. Both Strong and Hevy CSV header signatures are accepted.

1. In Gmail, create a filter that tags incoming Strong export emails.
2. Enable IMAP in Gmail settings.
3. Enable 2-step verification and create an app password.
4. Export your app password at runtime (never commit it):

```bash
export GMAIL_APP_PASSWORD='your-app-password'
```

5. Run secure email ingestion:

```bash
python3 -m lifting_data.cli --db data/lifts.db ingest-email \
  --imap-user your-email@example.com \
  --source-mailbox Strong \
  --processed-mailbox Strong/Processed \
  --allow-sender your-email@example.com
```

The command reads unread messages from the selected mailbox/label, validates sender and attachment type, ingests valid CSV files, deduplicates by message/attachment hash, and moves processed messages into `Strong/Processed`.

Sender safety: pass one or more `--allow-sender` values to restrict ingestion. If you intentionally want to allow all senders, add `--allow-all-senders` explicitly.

Optional extra guardrail for subject matching:

```bash
python3 -m lifting_data.cli --db data/lifts.db ingest-email \
  --imap-user your-email@example.com \
  --source-mailbox Strong \
  --processed-mailbox Strong/Processed \
  --allow-sender your-email@example.com \
  --subject-contains "Strong lifts"
```

Dry-run mode (validation without ingest/move):

```bash
python3 -m lifting_data.cli --db data/lifts.db ingest-email \
  --imap-user your-email@example.com \
  --allow-sender your-email@example.com \
  --dry-run
```

Hourly automation example via cron:

```bash
0 * * * * cd /path/to/lifting-data && /bin/bash -lc 'source .venv/bin/activate && export GMAIL_APP_PASSWORD="..." && python3 -m lifting_data.cli --db data/lifts.db ingest-email --imap-user your-email@example.com --source-mailbox Strong --processed-mailbox Strong/Processed --allow-sender your-email@example.com'
```

## Notes
- Re-importing the same CSV is safe. Duplicate sets are skipped automatically.
- Current schema stores derived metrics such as set volume and estimated 1RM.
- Re-importing identical or cumulative Hevy exports is safe; existing sets are skipped.
- Native Hevy workout exports cannot be imported back into Hevy. Hevy's import flow accepts Strong-format CSV.
