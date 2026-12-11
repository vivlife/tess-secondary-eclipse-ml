# Secondary eclipse recovery with a random forest

Can a random forest recover faint secondary eclipses that a signal-to-noise rule misses? To test this, I added simulated eclipses to noise measured in TESS observations and compared how often the two methods recovered them. The project was part of NASA SEES.

## Study design and results

I generated 4,800 trials from eight planetary systems. The simulated dips ranged from 25 to 400 parts per million. Some were placed at the predicted eclipse phase, while controls contained a dip at another phase or noise alone. I trained a 500-tree random forest on 11 measurements per trial. Each planet served once as the test case, with its trials excluded from training and cutoff selection. Both methods required a positive fitted depth and a weaker signal at nearby phases.

Across 1,920 test trials, the ROC AUC was **0.927**. The classifier recovered **375 of 960** injected eclipses and flagged one control. The signal-to-noise rule recovered **309 of 960** and flagged none. The forest recovered more injections overall, although the rule worked better on some planets.

## Files

- [Study code](source/leaps/secondary_ml.py) and [tests](source/tests/test_secondary_ml.py)
- [Trial tables for all eight planets](data/)
- [Results and predictions](results/)

## Repeat the eight-planet evaluation

Run from the repository root. This reruns the classifier and comparison from the saved trial tables without downloading the original FITS files or opening the desktop application.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "leaps-exoplanet[ml] @ git+https://github.com/araysuter/LEAPS.git@be4efd445c124f4e48a242cbc37fe495301eade3" "scikit-learn==1.7.2"
```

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

## Source and data

The experiment was integrated into [LEAPS](https://github.com/araysuter/LEAPS), which is a dependency for rerunning it. The [original study files](https://github.com/araysuter/LEAPS/commit/be4efd445c124f4e48a242cbc37fe495301eade3) are included here under the [upstream MIT license](source/LICENSE). The TESS light curves came from the [Mikulski Archive for Space Telescopes](https://mast.stsci.edu/).
