# Outputs and export

## Work folder

```
<work_dir>/
  template.npz, barrel_index.csv        atlas template; barrel names (index -> A1 ... Delta)
  summary.csv, contact_sheet_D2.png     every brain's chosen fit
  <brain>/                              the chosen fit, with the source repository's file names
    barrels_corrected_full.tif, ccf_field_{0,1,2}.tif, <brain>_coronal.png
    h1/metrics.json, flatcoords.npz, l4_bottom_patches.csv, <brain>_h1_flat_fit.png
    chosen.json                           which candidate; chosen by review or automatically
    seeds.json                            the seeds of a seeded brain
    registration_info.json                after the final export
    candidates/<name>/, <name>.log        every candidate fit (same layout, plus h1/debug*.npz)
    report/                               report PDF, paper figures
  review/                               review page; decisions in review/db/
  final/                                final table, Anatomy export table, README.txt
```

## One fit

| File | Content |
|---|---|
| `barrels_corrected_full.tif` | uint8 barrel index per voxel, brainreg downsampled sample space (same grid as the downsampled ch0). Names in `barrel_index.csv`: 1–29 = A1…E8, then Alpha, Beta, Delta, Gamma; 0 = outside. |
| `ccf_field_{0,1,2}.tif` | corrected Allen CCF position of every voxel in mm, brainreg deformation-field convention (10 µm CCF voxel = value × 100); NaN outside the barrel-field columns |
| `h1/metrics.json` | fit quality and settings ([Metrics](Metrics)) |
| `h1/flatcoords.npz` | flat coordinate of every working voxel (raw and corrected), L4 bottom and white-matter depth per flat pixel |
| `h1/l4_bottom_patches.csv` | L4 bottom per 100 µm flat patch |
| `h1/debug.npz`, `debug3d.npz` | every intermediate step, in candidates only (used by the report and review page; ~0.3 GB) |

`chosen.json`: `{brain, candidate, source: auto / review, decision, note, decided_at, chosen_at, passes, candidates}`.
A brain decided `use_global` has no fit files at its top level.

## Final export

Written by the end-to-end command once every brain is decided, or by `finalize` for the decided ones.

- `<brain>/registration_info.json`:

```json
{
 "brain": "AB077", "mouse_id": "AB077", "hemisphere": 1, "decision": "use_local", "candidate": "ch1",
 "note": "", "decided_at": "2026-11-20T11:37:15.498Z", "exported": "2026-11-20",
 "contrast_after": 0.83, "contrast_both": 0.83, "n_matched": 24, "err_tps_loo_um": 45.5, "err_initial_um": 105.7,
 "l4_offset_um": -100, "naming_ambiguous": false, "ccf_label_agreement": 0.90, "image_channel": 1
}
```

- `final/final_registration_table.csv`: one row per brain (the same fields).

### Anatomy folders (`[export] anatomy_glob`)

One brain per **mouse** (mouse id from `mouse_regex` on the brain name), copied into every session folder that
matches `anatomy_glob`, in its `anatomy_subdir` (default `wS1_barrel_registration/`):

- files: `barrels_corrected_full.tif`, `ccf_field_{0,1,2}.tif`, `barrel_index.csv`, `metrics.json`,
  `l4_bottom_patches.csv`, the report, `registration_info.json`, `README.txt`;
- several brains of one mouse (e.g. `MH038` and `MH038cmdii`): the `use_local` brain with most probe tracks, then
  highest contrast; with none, `registration_info.json` says `use_global`;
- every folder written, and mice without an Anatomy folder, are listed in `final/anatomy_export.csv`;
- rerunning replaces the `anatomy_subdir` folder in every listed session.

## Using the results

For a unit or channel with a global CCF position (e.g. NWB `ccf_atlas_{ap,dv,ml}`, µm on the 10 µm grid):

1. Read the session's `registration_info.json`. `use_global` → keep the global labels.
2. `use_local`: every sample voxel near the barrel field has a global CCF position (brainreg
   `deformation_field_{0,1,2}` × 100) and a corrected one (`ccf_field_{0,1,2}` × 100). A k-d tree on the global
   positions finds the unit's sample voxel; there read the corrected CCF position, the barrel
   (`barrels_corrected_full.tif` + `barrel_index.csv`) and the layer (structure of the barrel atlas at the corrected
   CCF voxel). Outside the barrel columns `ccf_field` is NaN: keep the global position.

## Cells

Whole-brain cell detection: `python -m barrelreg -c config.toml export` writes `<ID>_wS1_cells_ccf.csv` (CCF voxel /
µm, structure, barrel, layer, `fit_ok`) per brain and `all_mice_wS1_cells_ccf.csv`.
