# Secondary eclipse recovery with a random forest

This repository presents the computational study from the NASA SEES Exoplanet Transits Team. The study tested whether a random forest could recover simulated secondary eclipses in TESS light curves more often than a fixed rule based on the fitted dip. It is an extract of the [July 2026 LEAPS study](https://github.com/araysuter/LEAPS/commit/be4efd445c124f4e48a242cbc37fe495301eade3). The LEAPS application and its interface remain in the upstream repository.

## Study design and results

The study generated 4,800 trials from eight planetary systems. Each trial contained a trapezoidal dip at the predicted eclipse phase, a similar dip at a different phase, or noise alone. The artificial signals ranged from 25 to 400 parts per million. The fitting code measured 11 features per trial, including fitted depth, uncertainty adjusted for correlated noise, and the strength of nearby dips. For each planet, a 500-tree random forest trained on trials from the other seven; only those seven planets contributed to the choice of cutoff. The eighth planet's test trials were then scored. The positive-depth and nearby-phase checks were applied alongside the forest's score cutoff.

The pooled ROC AUC was **0.927** over **1,920 held-out trials**. At the chosen cutoffs, the classifier recovered **375 of 960** injected eclipses and flagged **1 of 960** controls. The fixed rule recovered **309 of 960** and flagged **0 of 960** controls. Performance varied by planet. These results measure recovery of artificial eclipses on measured TESS noise; they do not establish that the model can discover new eclipses.

## Files

- [`source/leaps/secondary_ml.py`](source/leaps/secondary_ml.py) is the unchanged study module, containing trial generation, feature measurement, training, and evaluation. [`source/tests/test_secondary_ml.py`](source/tests/test_secondary_ml.py) contains the original tests, including a check against data leakage across planets. Both files depend on the pinned LEAPS backend.
- [`data/`](data/) contains the eight original numeric trial tables. Each accompanying JSON file retains only the planet name and feature list needed to load the trials. The numeric directory prefixes preserve the order used in the original analysis.
- [`results/`](results/) contains the original figure and held-out predictions. The original summary retains its reported metrics with local file paths replaced by repository-relative paths.

## Repeat the eight-planet evaluation

The following commands run the original analysis from the saved feature tables. They do not regenerate the trials from FITS observations or require launching the LEAPS interface.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "leaps-exoplanet[ml] @ git+https://github.com/araysuter/LEAPS.git@be4efd445c124f4e48a242cbc37fe495301eade3" "scikit-learn==1.7.2"
```

Run from the root of this repository:

```bash
python - <<'PY'
from pathlib import Path
from shutil import copy2, copytree
from tempfile import TemporaryDirectory

from leaps.project import ProjectWorkspace
from leaps.secondary_ml import CrossTargetSecondaryEclipseMLService

tables = sorted(Path("data").glob("*/ml-trials.csv"))
assert len(tables) == 8, "Expected eight target tables; run from the repository root."
with TemporaryDirectory() as work:
    project = ProjectWorkspace.create(Path(work) / "evaluation")
    current = project.outputs_dir / "secondary_eclipse_ml"
    current.mkdir()
    for name in ("ml-trials.csv", "ml-summary.json"):
        copy2(tables[-1].with_name(name), current / name)
    result = CrossTargetSecondaryEclipseMLService().run(project, tables[:-1])
    copytree(result.output_path, "reproduced", dirs_exist_ok=True)
    print(f"Pooled ROC AUC: {result.aggregate_auc:.6f}")
PY
```

## Source and data attribution

The source snapshot retains the [upstream MIT license and notice](source/LICENSE). LEAPS and the underlying HOlomon Photometry Software (HOPS) are credited in the [upstream project](https://github.com/araysuter/LEAPS). The trial tables derive from calibrated NASA TESS light curves available through the [Mikulski Archive for Space Telescopes](https://mast.stsci.edu/). This repository packages the study after completion and does not claim authorship of the broader LEAPS or HOPS applications.
