# Data Reorganization

Simulation output files are large and organized for the simulator's convenience, not for analysis. The code in this directory reads those files and rewrites their contents in forms that the rest of the repository uses: spike lists, burst and avalanche tables, windows of spikes before bursts, and adjacency matrices.

## Inputs

- **Graphitti/BrainGrid HDF5 output** (`<name>.h5`), in particular the `spikesProbedNeurons` dataset (one column per neuron, listing that neuron's spike times in timesteps, zero-padded), the `spikesHistory` dataset (spike counts in 10 ms bins), and the neuron location datasets `xloc` and `yloc`. Recent Graphitti releases write one `Neuron_N` dataset per neuron instead; convert those files first with [`scripts/python/getSpikesProbedNeurons.py`](../scripts/python) and `getSpikesHistory.py`.
- **Graphitti XML output**, for the STDP and `readMatrix` code.
- **Cereal binary serialization files** of synaptic weights, for the cereal converter.

Most MATLAB functions here take an argument `h5dir`: the path of the simulation's HDF5 file *without* the `.h5` extension. They read `<h5dir>.h5` and read and write intermediate CSV files in a directory with the same name, `<h5dir>/`, which must already exist. Times are in simulation timesteps (0.1 ms) unless stated otherwise.

## Contents

### `matlab/`: spike, burst, and window extraction

The usual order is:

1. `getSpikeTimes(h5dir)` converts `spikesProbedNeurons` into `allSpikeTime.csv` (each row: a timestep, then the one-based IDs of the neurons that spiked at it) and `allSpikeTimeCount.csv` (timestep, number of spikes). It refuses to overwrite existing files. `getSpikeTimes2` reads the HDF5 file in chunks and writes `allSpikeTime2.csv` and `allSpikeTimeCount2.csv`; copy or rename these to the unsuffixed names before continuing, without overwriting existing results.
2. `getWindows(h5dir)` groups spikes into avalanches using the mean interspike interval, and writes `allAvalanche.csv` and `allBurst.csv` (avalanches large enough to be bursts, with inter-burst intervals).
3. `makeAllSequence` and `makeSequence` turn windows of spikes before bursts into (t, x, y) sequences for machine learning; see [`ML/`](../ML).

Utility functions:

- `getH5datasetSize(h5dir, dataset)`: size of an HDF5 dataset. `getH5datasetSizeNew` also takes the simulation file's path without `.h5`.
- `readSpikesProbedNeurons` and `readSpikesProbedNeuronsChunk`: read part of `spikesProbedNeurons`, to avoid running out of memory.
- `getMeanISI(h5dir, p)`: mean interspike interval, in timesteps, for a population of `p` neurons.
- `getDistances(n1s, n2s, xlocs, ylocs)`: distances between pairs of neurons. Neuron indices are MATLAB one-based; locations are zero-based grid coordinates.
- `getPartialSeq(data, window, gap)`: take a sub-window of a (t, x, y) sequence, with times relative to its first spike. Used by the `ML/` code.
- `getWindowData`, `getWindowData2`, `getTimeStepSpikes`: earlier (2017–18) versions of the window and spike-time extraction, with input file names hard-coded. `getTimeStepSpikes.m` has a typo on its first line (`funciton`) and won't run as is.

### `matlab/STDP/`: network structure after STDP

Reads a Graphitti STDP simulation's XML output into a MATLAB graph and computes centrality measures. See [`matlab/STDP/README.md`](matlab/STDP/README.md).

### `C++/readMatrix/`: MATLAB MEX function to read XML matrices

`readMatrix.cpp` is a MEX function, `A = readMatrix(filename, matname)`, that reads a named matrix (dense, sparse, or diagonal) from a simulator XML output file. It is used by the [`Ratime/`](../Ratime) code. The `Makefile` dates from 2016: it expects the [TinyXML](https://sourceforge.net/projects/tinyxml/) library in `../tinyxml` (not included here) and a hard-coded MATLAB R2010b path, and it would need updating to build with current MATLAB. Issue #19 is about replacing these MEX functions with native MATLAB code.

### `C++/cerealSynapticWeightConverter/`: synaptic weights to CSV

Converts synaptic weights saved with the [Cereal](https://uscilab.github.io/cereal/) serialization library to a CSV file. See [`C++/cerealSynapticWeightConverter/README.md`](C++/cerealSynapticWeightConverter/README.md). The `cereal/` subdirectory is a copy of the third-party library.

## Requirements

- MATLAB, with no extra toolboxes for most functions. The `STDP` code uses MATLAB's graph and network functions (base MATLAB).
- A C++ compiler for the converter and MEX code; MATLAB's `mex` command for `readMatrix`.

## Contributing

Before changing code here, read the [Contributing Guide](../CONTRIBUTING.md), which covers our coding conventions and style guide.
