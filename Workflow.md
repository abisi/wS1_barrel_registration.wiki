# Workflow

```
select brains → fit (automatic) → report → review on the page ⇄ seeded refit → final export
```

One command runs it end to end; rerun it after each review session, it picks up where it stopped:

```bash
python -m barrelreg -c config.toml                 # every brain in the brain table
python -m barrelreg -c config.toml AB147 AB151     # or some brains
```

Each run, per brain: fit the missing candidates → run the seeded fits requested on the review page → choose the
brain's fit → write the report → summary → if brains are left to decide, serve the review page (until Ctrl+C);
once every brain is decided, write the final export.

## 1. Install and configure (once)

```bash
pip install .
cp config.example.toml config.toml     # edit the paths (comments in the file)
python -m barrelreg -c config.toml convert-flatmap    # ~5 min, ~10 GB RAM
python -m barrelreg -c config.toml build-template     # ~2 min
```

Inputs:

| What | Where |
|---|---|
| brainreg output per brain | `registered_atlas.tiff`, `registered_hemispheres.tiff`, `deformation_field_{0,1,2}.tiff`, downsampled image channels (ch0 = autofluorescence, plus any others such as ch1), at 10 or 20 µm, any atlas with Allen region IDs |
| brain table (`registration_params`) | csv, one row per brain: `brain` + the columns used in `dir_pattern` to find its brainreg folder. Selecting brains = rows of this table (or names on the command line) |
| atlases | `allen_mouse_bluebrain_barrels_10um` (brainglobe), Blue Brain `flatmap_float.nrrd` |
| probe tracks (optional) | brainglobe segmentation below each brainreg folder (`segmentation/sample_space/tracks/*.points`); optional probe table (`mouse_name, probe_id, target_area`) to mark the wS1 tracks |

Settings (`[fit]` in `config.toml`):

| Setting | Default | Meaning |
|---|---|---|
| `profile` | `"default"` | `"default"`: this workflow. `"aster"`: the source repository's fit (below) |
| `hemispheres` | `[1]` | 1 = left, 2 = right (brainglobe). The default profile fits one hemisphere |
| `sharpen` | `[0, 1]` | fits with and without sharpening (unsharp mask, σ 60 µm) |
| `lesion_mask` | `false` | mask large lesions; turn on for damaged brains |
| `channels` | all present | image channels fitted, one candidate each |
| `jobs`, `threads` | 4, 4 | fits in parallel (15–30 GB RAM each), OMP threads per fit |

`[tracks]`: track glob, probe table, target area. `[export]`: Anatomy folder pattern, mouse id regex.

## 2. Fit

Every brain gets one **candidate fit** per image channel × sharpening amount (`ch0`, `ch0_sharp1`, `ch1`,
`ch1_sharp1`). Each: wide search (rotation ±30°, scale 0.6–1.5, shift ±800 µm) with local refinement, L4 slab fitted
every 50 µm from −350 to +150 µm around the image's L4 bottom with the depth of best barrel contrast kept, point
matching, thin-plate spline, contrast refinement ([Methods](Methods)). About 1 hour per candidate on one core; a
seeded fit about 10 minutes.

Until you decide, the brain's fit is chosen automatically: the passing candidate (contrast ≥ 0.30) with the highest
contrast averaged over the channels. `chosen.json` says which and why.

## 3. Report

`<work_dir>/<brain>/report/<brain>_report.pdf`:

- **page 1**: every candidate on its own L4 slab next to the global barrels, with its metrics and the barrel each
  probe track lands in; the chosen fit framed;
- **one page per probe track** in the barrel field (targeted to wS1 when a probe table is given): flat L4 global vs
  refined with the probe dye, coronal slice at the track, barrel along the probe by depth; also saved as
  `<brain>_h1_<track>_paper_figure.{png,pdf,svg}`.

## 4. Review

The command ends by serving the [review page](Review-page) at http://localhost:8000 (on a remote machine first
`ssh -L 8000:localhost:8000 <server>`). Without fitting: `python -m barrelreg -c config.toml review`.

Per brain: **Use A** (this fit is right), **Global is better** (the brain keeps the brainreg labels), or **Redo** +
**Seed this brain** (no fit is right, or one could be better). Seeding: click the barrel centres the page asks for
(5–15, spread over the field), **Save and request fit**. Then Ctrl+C and rerun the command: the seeded brain gets four
seeded candidates (`seeded_ch0`, …) and comes back under **To decide**.

## 5. Final export

When every brain has a decision (use a fit, or global):

- `<work_dir>/<brain>/registration_info.json`: decision, fit, metrics;
- `<work_dir>/final/final_registration_table.csv`: one row per brain;
- with `[export] anatomy_glob`: each mouse's fit copied to its session Anatomy folders
  ([Outputs and export](Outputs-and-export)).

## Single steps

`python -m barrelreg -c config.toml <step> [brains]`:

| Step | Does |
|---|---|
| `fit` | missing candidate fits (`--force`: refit) |
| `refit` | seeded fits for pending requests from the review page |
| `report` | reports (`--force`: all) |
| `review` | build and serve the review page (`--no-serve`: build only; `--port`) |
| `finalize` | final export (decided brains only) |
| `summarize` | `summary.csv`, contact sheet |
| `run B [--hemisphere h]` | one fit with the settings in the environment (`BARRELREG_*`, used by the pipeline per candidate) |
| `export` | overview figures, cells → CCF (`--no-cells`) |
| `convert-flatmap`, `build-template` | setup, once |

## Profile `aster`

`profile = "aster"` reproduces the source repository
([LanaSmith1313/wS1_barrel_registration](https://github.com/LanaSmith1313/wS1_barrel_registration)): one fit per brain
with its settings (search ±20°, scale 0.7–1.4, shift ±600 µm; two L4 depths, most matched barrels wins; ch0; no
sharpening, refinement or review), written to `<work_dir>/<brain>/`, then summary and export.

| | `aster` | `default` |
|---|---|---|
| Fits per brain | 1 | 1 per image channel × sharpening amount |
| Search | ±20°, scale 0.7–1.4, shift ±600 µm | ±30°, scale 0.6–1.5, shift ±800 µm, local refinement |
| L4 depth | two picks, most matched barrels | 11 depths, highest barrel contrast |
| Channel | ch0 | all |
| Sharpening, contrast refinement | no | yes |
| After fitting | summary, export | report, review, seeded refits, final export |
