# einvoice-classifier: DGII setup, from clone to 15M items classified

This runbook sets up the public `einvoice-classifier` with the current Dominican Republic configuration, then classifies the 15.25M distinct item descriptions in `ITEMS_DISTINTOS_ENERO2025_ABRIL2026.csv`.
It comes with DGII material that must stay private: keep the handoff folder and everything made from it out of any public place.
It was checked against `einvoice-classifier` main at commit `02468b9`.
Lines marked **Coming update** describe what a coming update to the public repository adds; until then, follow the step as written.

## The handoff folder

You receive this folder:

```
dgii-handoff/
  profiles-do/                                     the Dominican country pack
  models/tier1/svc-cal-80000-20261117-794b4f8f/    tier-1 model
  models/tier3/tier3-model-80-20261117-ab77956b/   tier-3 model
  data/ITEMS_DISTINTOS_ENERO2025_ABRIL2026.csv     the 15.25M distinct item descriptions
  dgii-setup-runbook.md                            this file
```

Download it to a local disk, outside any OneDrive, SharePoint-synced, iCloud or Dropbox folder.
The steps below create a `work/` folder inside it for intermediate files.

## The configuration

- Country pack `profiles/do`.
- Normalization `canonical-v1`.
- Tier 1 `svc-cal-80000-20261117-794b4f8f`, trained on e-invoice data.
- No tier 2: the worker runs with `--no-tier2`.
- Tier 3 `tier3-model-80-20261117-ab77956b`, a fine-tuned ONNX model that runs locally.
- Threshold policy `profiles/do/thresholds/v4.yaml`.
- Intake rules `profiles/do/intake_rules/v2.yaml`.
- No LLM, so no calls to any cloud model service.

Commands are written for bash or zsh on macOS or Linux.
Where macOS and Linux differ, both forms are given.

## 1. Set the two folder variables

What it does: names where the handoff folder is and where the repository will be cloned, so every later command can use them.

Choose both paths, then run, with your own paths:

```bash
export HANDOFF=/path/to/dgii-handoff REPO=/path/to/einvoice-classifier
```

Check: `ls "$HANDOFF"` lists `profiles-do`, `models`, `data` and `dgii-setup-runbook.md`, and `ls "$REPO"` says the path does not exist yet.

Variables last only for one terminal: run this line again in every new terminal you open for these steps.
`$REPO` must not be inside a cloud-synced folder either: the Python environment and a 28 GB Docker volume next to a sync layer make everything slow or unreliable.

## 2. Check the prerequisites

What it does: confirms the tools and the disk space the run needs.

```bash
docker --version && docker compose version && python3.13 --version && git --version && openssl version && df -h "$HANDOFF"
```

Check: each tool prints its version, Python prints 3.13.x, and the disk has at least 45 GB free.

- Docker with Compose v2: Docker Desktop on macOS, Docker Engine with the compose plugin on Linux.
  On Docker Desktop, give it about 8 GB of memory and all CPUs (measured on 12 CPUs, 8 GB).
- Python 3.13, called explicitly as `python3.13` if your default `python3` is another version.
- Disk, measured:
  - The database volume reached 28.6 GB once tier 1 and the export were done, before tier 3 had run.
  - The JSONL parts of the source file take 1.4 GB.
  - Free disk fell by about 23 GB during the run.
  - Have at least 45 GB free before you start.
  - On Linux, Docker keeps its volumes under `/var/lib/docker`: check that disk with `df -h /var/lib/docker`.
- Port `127.0.0.1:8501` free for the dashboard.
  Postgres publishes no port, so it clashes with nothing on the host.

## 3. Clone the repository

What it does: gets the public code.

```bash
git clone https://github.com/WBG-ITS-Innovation/einvoice-classifier.git "$REPO" && cd "$REPO"
```

Check: `git status` prints `nothing to commit, working tree clean`.

Run every later command from `$REPO` unless a step says otherwise.

## 4. Create the Python environment

What it does: installs the command-line tool used by `einvoice setup` in step 7.

```bash
cd "$REPO" && python3.13 -m venv .venv && source .venv/bin/activate && python -m pip install --upgrade pip && python -m pip install -r requirements.txt
```

Check: `python --version` prints Python 3.13.x and `python -m einvoice --help` prints the command list.

Optional: `pytest` runs the default test suite with no database; it should pass.
In a new terminal, run `cd "$REPO" && source .venv/bin/activate` again before using `python -m einvoice`.

## 5. Copy in the country pack and models, untracked

What it does: copies the pack and the two models into the repository as real files, never symlinks, and hides them from git so they can never be committed.

First hide both directories from git:

```bash
cd "$REPO" && printf '/profiles/do/\n/models/\n' >> .git/info/exclude
```

Then copy:

```bash
cd "$REPO" && cp -R "$HANDOFF/profiles-do" profiles/do && mkdir -p models && cp -R "$HANDOFF/models/." models/
```

Check: `git status --short` prints nothing, `git status --ignored --short` lists `!! models/` and `!! profiles/do/`, and `ls models/tier1 models/tier3` shows `svc-cal-80000-20261117-794b4f8f` and `tier3-model-80-20261117-ab77956b`.

- Tier 1 holds `manifest.json`, `parity.jsonl` and `pipeline.joblib` (150 MB).
- Tier 3 holds `manifest.json`, `model.onnx`, `tokenizer.json`, `parity.jsonl` and `holdout.jsonl` (532 MB).
- These files contain real line descriptions: never commit them, and never push the Docker image built in step 8, which bakes in `profiles/do`.

## 6. Give the stack its own names

What it does: a `compose.override.yaml`, which git ignores, gives this stack its own project, volume and network names, its worker command and the dashboard's read-only login, so it never touches any other stack of this project on the machine.

Generate the dashboard password and keep it for step 9:

```bash
openssl rand -hex 16
```

Check: it prints 32 hexadecimal characters.

Create `$REPO/compose.override.yaml` in a text editor (not with a pasted heredoc) with this content, replacing `<DASHBOARD_PASSWORD>` with that password:

```yaml
name: einvoice-dgii
volumes:
  einvoice_pgdata:
    name: einvoice_dgii_pgdata
networks:
  einvoice_net:
    name: einvoice_dgii_net
services:
  dashboard:
    environment:
      EINVOICE_DSN: postgresql://dashboard:<DASHBOARD_PASSWORD>@postgres:5432/einvoice
  worker:
    command: ["worker", "--no-tier2"]
```

Check: `git check-ignore compose.override.yaml` prints `compose.override.yaml`.

From now on use plain `docker compose ...` in `$REPO`, never `docker compose -f compose.yaml ...`: `-f` skips the override and acts on a stack with the default names.

## 7. Write `.env`

What it does: `einvoice setup` writes `.env`, and first loads each model the way the worker will, to prove it works under the pack.

Create `$HANDOFF/work/setup-answers.yaml` in a text editor with this content:

```yaml
database_location: compose
country_pack: profiles/do
threshold_policy: v4.yaml
tier1_model: svc-cal-80000-20261117-794b4f8f
tier2_index: none
tier3: model
tier3_model: tier3-model-80-20261117-ab77956b
intake_rules: yes
write: yes
```

Run setup with the pack also set in the environment, which it needs to load the models under the DO pack:

```bash
cd "$REPO" && source .venv/bin/activate && EINVOICE_COUNTRY_PACK=profiles/do python -m einvoice setup --answers "$HANDOFF/work/setup-answers.yaml"
```

Check: it shows the change to `.env` and ends with `wrote .../.env. Next:`.

Then set the normalization by its current name and give the images their own tags.
This `sed -i.bak` form works on both macOS and Linux; the backup holds the database password, so it is deleted at once:

```bash
cd "$REPO" && sed -i.bak -e 's/^EINVOICE_NORMALIZATION=.*/EINVOICE_NORMALIZATION=canonical-v1/' -e 's/^# *EINVOICE_IMAGE_TAG=.*/EINVOICE_IMAGE_TAG=einvoice-dgii:dev/' -e 's/^EINVOICE_DASHBOARD_TAG=.*/EINVOICE_DASHBOARD_TAG=einvoice-dgii-dashboard:dev/' .env && rm .env.bak
```

Check: `grep -E '^EINVOICE_(COUNTRY_PACK|NORMALIZATION|POLICY|TIER1_MODEL|TIER3_MODEL|INTAKE_RULES|IMAGE_TAG|DASHBOARD_TAG)=' .env` prints these eight lines, in this or another order:

```
EINVOICE_COUNTRY_PACK=profiles/do
EINVOICE_POLICY=profiles/do/thresholds/v4.yaml
EINVOICE_TIER1_MODEL=/models/tier1/svc-cal-80000-20261117-794b4f8f
EINVOICE_TIER3_MODEL=/models/tier3/tier3-model-80-20261117-ab77956b
EINVOICE_INTAKE_RULES=profiles/do/intake_rules/v2.yaml
EINVOICE_NORMALIZATION=canonical-v1
EINVOICE_IMAGE_TAG=einvoice-dgii:dev
EINVOICE_DASHBOARD_TAG=einvoice-dgii-dashboard:dev
```

`git status --short` still prints nothing, because git ignores `.env`.

**Coming update:** it adds `EINVOICE_WORKER_OUTPUT_CHUNK`, `EINVOICE_WORKER_SNAPSHOT_EVERY`, `EINVOICE_WORKER_METRICS_FOLD_EVERY` and `EINVOICE_DASHBOARD_REFRESH_SECONDS` to `.env.example`; keep their defaults unless its notes say otherwise.

## 8. Build and start the stack

What it does: builds the images and starts Postgres and the worker; on its first start the worker creates the database tables and promotes the pack's taxonomy and threshold policy.

```bash
cd "$REPO" && docker compose config | grep -E '^name:|name: einvoice_dgii|--no-tier2' && docker compose build && docker compose up -d
```

Check: the first command prints `name: einvoice-dgii`, `name: einvoice_dgii_net`, `name: einvoice_dgii_pgdata` and `- --no-tier2`, and after a minute or two `docker compose ps` shows `einvoice-dgii-postgres-1` and `einvoice-dgii-worker-1` as `healthy`.

Confirm what the worker loaded:

```bash
docker compose logs worker | grep -E 'tier [123]:|intake rules|applied' | head -20
```

Check: the log shows `tier 1: tier1.svc-cal svc-cal-80000-20261117-794b4f8f`, `tier 2: off`, `tier 3: tier3.model tier3-model-80-20261117-ab77956b`, `intake rules: v2 (24 patterns)` and `applied 001_initial_schema.sql` through `applied 010_invoice_landing.sql`.

**Coming update:** it adds migration `011`, so the log then runs to `applied 011_...`.

```bash
docker compose exec postgres psql -U einvoice -d einvoice -c "SELECT kind, version, action FROM reference_changes ORDER BY occurred_at;"
```

Check: taxonomy `v1` and threshold policy `v4`, each loaded and promoted.

```bash
docker compose run --rm einvoice config show | grep -E 'COUNTRY_PACK|NORMALIZATION|POLICY|TIER1_MODEL|TIER3_MODEL|INTAKE_RULES'
```

Check: pack `profiles/do`, `canonical-v1`, policy v4, both models and intake rules v2, as in step 7.

## 9. Start the dashboard through a read-only login

What it does: creates a `dashboard` database login that can only read, then starts the dashboard with it.

Type the password from step 6 into the shell (nothing is shown as you type), and check it is not empty:

```bash
read -rs DASH_PW && echo ${#DASH_PW}
```

Check: it prints `32`.

```bash
docker compose exec postgres psql -U einvoice -d einvoice -c "CREATE ROLE dashboard LOGIN PASSWORD '$DASH_PW'; GRANT einvoice_readonly TO dashboard;" && docker compose --profile dashboard up -d --build
```

Check: psql prints `CREATE ROLE` and `GRANT ROLE`, and http://127.0.0.1:8501 loads the page with no connection error.

## 10. Keep the machine awake

What it does: stops sleep from pausing Docker during a run of more than a day.

On a laptop, plug in to mains power and leave one of these running in a separate terminal until step 13 is done.

macOS:

```bash
caffeinate -dimsu
```

Linux with systemd:

```bash
systemd-inhibit --what=sleep:idle --why="einvoice replay" sleep infinity
```

Check: the command keeps running with no output.
A server that never sleeps needs neither.

## 11. Convert the source file into loadable parts

What it does: the source file has one description per line, with no header, no id and unescaped quotes, so it cannot be read as CSV; this turns it into JSONL parts of 250,000 lines, each line with a unique `invoice_id` (`DIST-<source line number>`) and `line_no` 1.

Create `$HANDOFF/work/split_distinct.py` in a text editor with this content:

```python
import argparse
import json
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("source")
parser.add_argument("out_dir")
parser.add_argument("--part-size", type=int, default=250_000)
args = parser.parse_args()

out = Path(args.out_dir)
out.mkdir(parents=True, exist_ok=False)
written = blank = part = in_part = 0
handle = None
with open(args.source, encoding="utf-8-sig", newline="\n") as source:
    for number, raw in enumerate(source, start=1):
        description = raw.rstrip("\r\n")
        if not description.strip():
            blank += 1
            continue
        if handle is None or in_part >= args.part_size:
            if handle is not None:
                handle.close()
            part += 1
            in_part = 0
            handle = open(out / f"part-{part:03d}.jsonl", "w", encoding="utf-8")
        record = {"invoice_id": f"DIST-{number:08d}", "line_no": 1, "description": description}
        handle.write(json.dumps(record, ensure_ascii=False) + "\n")
        written += 1
        in_part += 1
if handle is not None:
    handle.close()
print(f"{written} lines written in {part} parts; {blank} blank lines skipped")
```

```bash
python3.13 "$HANDOFF/work/split_distinct.py" "$HANDOFF/data/ITEMS_DISTINTOS_ENERO2025_ABRIL2026.csv" "$HANDOFF/work/replay-distinct"
```

Check: it prints `15254318 lines written in 62 parts; 25551 blank lines skipped`, and `du -sh "$HANDOFF/work/replay-distinct"` shows about 1.4 GB.

## 12. Load the 62 parts, once

What it does: lands every part in the `invoice_landing` table, one loader run per part, stopping at the first failure.

Run it in one terminal, once only, and do not start a second copy while it runs:

```bash
cd "$REPO" && for n in $(seq 1 62); do docker compose run --rm -T -v "$HANDOFF/work/replay-distinct:/replay:ro" demo-loader --input "/replay/$(printf 'part-%03d.jsonl' "$n")" || break; done
```

Check: each run prints `landed 250000 rows from /replay/part-NNN.jsonl` (the last one 4318), about 5 seconds per part, about 6 minutes in all; then:

```bash
docker compose exec postgres psql -U einvoice -d einvoice -c "SELECT count(*) FROM invoice_landing;"
```

Check: 15254318.

Landing a part twice is harmless, because ingest drops a line whose id is already in, but it doubles the ingest time.

## 13. Let the worker run, and watch it

What it does: nothing to type; the worker drains everything by itself, giving each phase priority over the next on every pass.

| Phase | What the worker does | Measured |
|---|---|---|
| Ingest | Moves landed rows into `invoice_items`; nothing is classified until landing is empty | about 8,400 to 12,700 rows/s, so about 20 to 30 minutes for 15.25M |
| Classify | Normalizes, sets aside numbers-only lines, applies the intake rules, the cache and tier 1; what tier 1 does not accept goes to `AWAITING_TIER3` | about 530 items/s, about 8 hours |
| Export | Copies every finished item into `classified_items_output` | started at about 330 rows/s and slowed to about 150 rows/s as the table grew; about 10 hours for 10.3M |
| Tier 3 | Classifies the `AWAITING_TIER3` queue; those results are then exported | not yet measured on this setup; an earlier run of this model managed about 125 lines/s on two 5-CPU workers, so expect roughly 11 to 22 hours for 4.95M |

Tier 3 starts only after the export queue is empty.

**Coming update:** it makes the export much faster, with its batch size set by `EINVOICE_WORKER_OUTPUT_CHUNK`, so the export phase should shrink from hours to minutes.

Watch the counts; the last query shows what answered each finished item:

```bash
docker compose exec postgres psql -U einvoice -d einvoice -c "SELECT (SELECT count(*) FROM invoice_landing WHERE ingested_at IS NULL) AS to_ingest, (SELECT count(*) FROM classified_items_output) AS exported;" -c "SELECT state, count(*) FROM invoice_items GROUP BY 1 ORDER BY 1;" -c "SELECT final_source, count(*) FROM invoice_items WHERE state = 'DONE' GROUP BY 1 ORDER BY 2 DESC;"
```

Check: `to_ingest` falls to 0, then `PENDING` falls to 0, then `exported` climbs, then `AWAITING_TIER3` falls.

The dashboard is at http://127.0.0.1:8501.
It does not refresh by itself: reload the page.
It caches each reading for 60 seconds, and one reading of 15M items takes about 25 seconds, so the first load after each minute is slow.
"Items arrived" counts every item, including those not yet classified; the other panels count finished items only.

**Coming update:** it adds an automatic refresh, set by `EINVOICE_DASHBOARD_REFRESH_SECONDS`, and precomputed counts, set by `EINVOICE_WORKER_SNAPSHOT_EVERY` and `EINVOICE_WORKER_METRICS_FOLD_EVERY`, which should make the page fast.

## 14. Done criteria

What it does: confirms the whole file is classified and published.

Run the count queries from step 13.

Check, when everything is finished:

- `to_ingest` is 0, and no item is `PENDING`, `PROCESSING`, `AWAITING_TIER3` or `TIER3_PROCESSING`.
- The item states add up to 15,254,318.
- `exported` equals the number of items in a finished state.

Measured once tier 1 and the intake rules were done, before tier 3:

| State or source | Items |
|---|---|
| DONE by intake rule | 4,338,678 |
| DONE by tier 1 | 3,084,129 |
| DONE by cache | 937,370 |
| UNCLASSIFIABLE_NUMERIC | 1,845,395 |
| OUT_OF_SCOPE | 97,559 |
| AWAITING_TIER3 | 4,951,187 |
| Total | 15,254,318 |

Tier 1 answered about 41% of the lines that reached it, in line with the 43% measured in an earlier run of the same configuration.
The final split of the 4.95M tier-3 lines will be added here once that phase has been measured.

## 15. Troubleshooting

Only problems actually met while setting this up.

| Symptom | Cause and fix |
|---|---|
| `einvoice setup` refuses tier 1: `the cleaning has changed since this bundle was built` | The pack was not in the environment, so setup loaded the model under the example pack. Run it as in step 7, with `EINVOICE_COUNTRY_PACK=profiles/do` before the command. |
| `einvoice setup` asks for the password of an existing volume | Another stack of this project on the machine already has a volume named `einvoice_pgdata`, and setup checks that fixed name. This stack uses `einvoice_dgii_pgdata`, which is new, so add `postgres_password: <a new password>` to the answers file. |
| Another stack starts running your image, or yours runs theirs | Both built `einvoice:dev`. Keep the image tags from step 7. |
| `compose.override.yaml` fails with `yaml: line N: could not find expected ':'` | A pasted command wrapped a line. Fix the file in a text editor so each key is on one line. |
| A pasted heredoc leaves the shell at `heredoc>` | Press Ctrl-C and create the file in a text editor instead. |
| Dashboard shows `fe_sendauth: no password supplied` | The password was empty when the login or the override was written. Check `${#DASH_PW}` is 32, run `docker compose exec postgres psql -U einvoice -d einvoice -c "ALTER ROLE dashboard PASSWORD '$DASH_PW';"`, put the same password in the override, and run `docker compose --profile dashboard up -d`. |
| A command acts on the wrong database | It was run with `docker compose -f compose.yaml`, which skips the override. Use plain `docker compose` in `$REPO`, or `docker exec einvoice-dgii-postgres-1 ...`. |
| Nothing moved for a while | The machine slept and paused Docker. Keep step 10's command running, on mains power. |
| Finished counts stay flat for a long time after loading | The worker ingests everything before it classifies, and exports everything before it starts tier 3. Check the queues with the queries in step 13. |
| Free disk runs low | Stop with `docker compose stop worker` (nothing is lost), free space, then `docker compose start worker`. |
| `.env` lists models you do not use (`EINVOICE_TIER2_INDEX`, `EINVOICE_EMBEDDING_MODEL`, another tier 1 or tier 3) | Lines left from an earlier setup. Tier-2 lines are ignored under `--no-tier2`; make sure the tier 1, tier 3, normalization and policy lines are exactly those in step 7, then run `docker compose up -d worker`. |
| `$HANDOFF` or `$REPO` is empty in a command | The terminal is new. Run step 1's `export` line again. |

To start over with an empty database, run `deploy/demo/walkthrough.sh reset` in `$REPO` and type `destroy`.
Because of the override it deletes only `einvoice_dgii_pgdata`.
After a reset, start again from step 8 and recreate the dashboard login in step 9.
