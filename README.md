# Secondary eclipse recovery with a random forest

This NASA SEES project tests whether a random forest recovers more simulated secondary eclipses than a signal-to-noise rule. The simulations use noise from TESS observations of eight planetary systems.

The experiment uses 4,800 trials with dips of 25 to 400 parts per million. Controls contain either a dip at another orbital phase or noise alone. Each planet serves as the test case once and contributes no trials to its model's training or cutoff selection.

The random forest recovers **375 of 960** injected eclipses and flags one control. The signal-to-noise rule recovers **309 of 960** and flags none. The pooled ROC AUC is **0.927**, but the rule recovers more injections on some planets.

## Files

- [Study code](source/leaps/secondary_ml.py) and [tests](source/tests/test_secondary_ml.py)
- [Trial tables for all eight planets](data/)
- [Results and predictions](results/)
- [Run the evaluation](docs/reproduce.md)

The experiment runs through [LEAPS](https://github.com/araysuter/LEAPS) under the [MIT license](source/LICENSE). The TESS light curves are available through [MAST](https://mast.stsci.edu/).
