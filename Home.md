# wS1 barrel registration wiki

Detailed documentation for the `barrelreg` package (method D2): how to run a dataset from raw brainreg output to final
per-mouse barrel maps, how to review the fits, what every metric means, and how the method works. The
[README](https://github.com/abisi/wS1_barrel_registration/blob/main/README.md) gives the short overview, installation and commands.

| Page | Content |
|---|---|
| [Workflow](Workflow) | the end-to-end command, inputs and settings, each step, single-step commands, profile `aster` |
| [Review page](Review-page) | the web page used to compare fits, decide and click seeds |
| [Metrics](Metrics) | every quality number: page columns, `metrics.json`, `summary.csv`, click agreement, probe barrel |
| [Methods](Methods) | the method in one page, and the candidates (channel, sharpening, lesion mask, seeded fit) |
| [Outputs and export](Outputs-and-export) | the work folder, files per fit, final export, Anatomy folders, using the results |
| [Troubleshooting](Troubleshooting) | known failure modes and what to try |

Longer background notes in `docs/`:
[D2_explained.md](https://github.com/abisi/wS1_barrel_registration/blob/main/docs/D2_explained.md) (the pipeline with figures),
[methods_explained.md](https://github.com/abisi/wS1_barrel_registration/blob/main/docs/methods_explained.md) (search, CPD, Hungarian matching, leave-one-out, thin-plate splines
from first principles), [questions_and_answers.md](https://github.com/abisi/wS1_barrel_registration/blob/main/docs/questions_and_answers.md).

## Glossary

| Term | Meaning |
|---|---|
| **brain** | one cleared brain, named by its folder (e.g. `AB140`, `MH038cmdii`). A mouse can have several brains (re-imaged or re-cleared). |
| **hemisphere** | brainglobe value 1 = left, 2 = right. The default profile fits one (`hemispheres = [1]`). |
| **global registration** | brainreg to the Allen / Perens atlas (whole brain). Places barrels to within about 0.5–1.5 barrels. |
| **fit / local registration** | the D2 fit of the atlas barrel map onto the barrels seen in the brain's own L4. |
| **candidate** | one fit of a brain with given settings (`ch0`, `ch1_sharp1`, `seeded_ch0`, …), in `<work_dir>/<brain>/candidates/<name>/`; called *variant* on the review page. |
| **pick / decision** | per brain: `use_local` (a chosen candidate), `use_global` (no fit is better than the global registration) or `redo`. |
| **seeds** | barrel centres clicked by hand on the flat L4 image; they replace the automatic search. Taken as ground truth. |
| **slab** | the thin layer of tissue at L4 depth that is flattened into the 2D L4 image. Its depth is given relative to the detected L4 bottom (µm, negative = above). |
| **flat grid** | the 2D template plane (10 µm pixels, `[row, col]`) in which the barrel map, the L4 images and the seeds live. |
