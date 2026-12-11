# Run the evaluation

Run these commands from the repository root to evaluate the classifier and signal-to-noise rule on the trial tables. The commands do not need raw FITS files or the desktop interface.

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

The evaluation writes to `reproduced/`. See [results](../results/) for the reference outputs.
