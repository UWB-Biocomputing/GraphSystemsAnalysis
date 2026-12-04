# Machine Learning: Predicting Bursts from Their Precursors

This code asks whether network bursts can be predicted from the spikes that come before them. It extracts windows of spikes just before each burst ("pre-burst") and windows well away from bursts ("non-burst"), represents each window as a sequence of (t, x, y) spike times and locations, and trains classifiers to tell the two apart. Regression code tries to predict *where* a burst will start. This work was done for J. Y.-H. Lee, "Machine Learning of Spatiotemporal Bursting Behavior in Developing Neural Networks," University of Washington, 2018.

For more recent work on the same question using graph neural networks, see [`GNN/`](../GNN). The notebooks in [`Avalanches/python/avalanche_and_burst_analysis_2.0`](../Avalanches/python/avalanche_and_burst_analysis_2.0) (2019) also train burst-prediction models in Python.

## Inputs

These files, in the simulation's data directory `<h5dir>/`, are produced by the code in [`DataReorganization/matlab`](../DataReorganization/matlab):

- `allSpikeTime.csv` and `allSpikeTimeCount.csv`, from `getSpikeTimes`;
- `allBurst.csv`, from `getWindows`.

Window sizes and gaps are counted in *spikes*, not time: a window of 100 is the 100 spikes before a burst, and a gap of 10 skips the 10 spikes immediately before the burst start.

## Workflow (`matlab/`)

1. **Find precursor windows.** `getPrecursors(h5dir, window, gapPre, gapNon)` writes `preBurst<window>_gap<gapPre>.csv` and `nonBurst<window>_gap<gapNon>.csv`, listing the start and end rows (in `allSpikeTime.csv`) of each window. `gapNon` must be larger than `window + gapPre`, so that non-burst windows don't overlap pre-burst ones.
2. **Extract sequences.** `getPrecursorData(h5dir, infile)` writes `<infile>_Seq.csv`, one row of t, x, y, t, x, y, ... per window, using `makeSequence` from `DataReorganization/matlab`. This uses the Unix `sed` command, so it runs on Linux or macOS only, and it can take many hours on a large simulation. (`makeAllSequence` in `DataReorganization/matlab` does the same job.)
3. **Classify.** `ML_runClassification(datadir)` reads pre-burst and non-burst sequence files from `<datadir>/MLdata/`, takes sub-windows of several sizes with `getPartialSeq`, runs the polynomial SVM classifier, and writes its held-out F1 score (in the legacy `accy` column), cross-validation loss, and training time to `MLdata/classification_<mask>.csv`. Check the input file names near the top of the function against what step 2 produced before running it.
4. **Plot.** `ML_plotRunDT` shows decision tree accuracy from `runDT.csv` (written by `runDT`) as an image over window size and gap.

Classifiers (each takes pre-burst data `X1` and non-burst data `X2`, and uses cross-validation):

- `ML_DT`: decision tree.
- `ML_linearSVM`, `ML_polySVM`, `ML_rbfSVM`: support vector machines with linear, polynomial, and RBF kernels.
- `Evaluate(actual, predicted)`: accuracy, sensitivity, specificity, precision, recall, F-measure, and G-mean.

Other files are earlier versions of the same steps, kept for reference: `DT`, `decisionTree`, `SVM`, `linearSVM`, `polySVM` (classifiers returning accuracy rather than F1 score); `runClassification`, `runDT`, `ML_runClassification1`, `ML_runDT_findGW`, `MML_runRBFclassification` (driver scripts for different parameter sweeps; `MML_runRBFclassification.m` defines a function named `ML_runClassification`, so MATLAB will warn about the mismatch); `precursorSeq` (a driver script for steps 1–2 that predates the current `getPrecursors` arguments); `ML_runRegression`, `stepwise`, and `makeImgArray`. Many of these read hard-coded file names from the current directory.

## Workflow (`python/`)

- `regression.py`: linear, ridge, lasso, and MLP regression to predict the burst origin location (x, y) from pre-burst data.
- `MLPregression.py`: grid search with 10-fold cross-validation for the MLP regressor.

Both read `preBurst100.csv` and `allBurstOriginXY.csv` from a path set at the top of the file (`tR_1.0--fE_0.90_10000/MLdata/` relative to the current directory), and print their results.

## Requirements

- MATLAB with the Statistics and Machine Learning Toolbox (`fitctree`, `fitcsvm`, `crossval`, `stepwiselm`).
- Python with `numpy` and `scikit-learn`.

## Contributing

Before changing code here, read the [Contributing Guide](../CONTRIBUTING.md), which covers our coding conventions and style guide.
