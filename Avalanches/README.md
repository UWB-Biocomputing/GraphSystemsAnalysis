# Avalanche Analysis

An *avalanche* is a cascade of events (spikes) that are close together in time and, for spatiotemporal avalanches, also close in space. This directory contains code that groups spikes from a simulated neural culture into avalanches, plots avalanche size distributions (to test for power-law, "critical" behavior), and relates avalanches to whole-network bursts.

There are two ways to define avalanches here:

- **Temporal:** consecutive spikes belong to the same avalanche if the time between them is less than a threshold, usually the network's mean interspike interval (ISI).
- **Spatiotemporal:** a spike joins an avalanche if it is within `tau` timesteps *and* within `radius` grid units of a spike already in that avalanche. When a spike links several avalanches, they are merged.

## Inputs

All of this code starts from a spike list derived from a Graphitti (or older BrainGrid) simulation's HDF5 output:

- `allSpikeTime.csv` for the C++ programs: one row per active timestep; the first column is the timestep, and the remaining columns are one-based neuron IDs. Produced by [`DataReorganization/matlab/getSpikeTimes.m`](../DataReorganization/matlab/getSpikeTimes.m). Notebook `05_extract_spike_data.ipynb` instead writes one row per spike (`time_step,xloc,yloc,id,starter`, with zero-based IDs), which is not interchangeable with this grouped format.
- `allSpikeTimeCount.csv`: timestep and number of spikes at that timestep, also from `getSpikeTimes.m`.
- For the spatiotemporal code, neuron locations: neurons are laid out on a 100 × 100 grid, and the code computes (x, y) from the neuron ID.

If the simulation was run with a recent Graphitti release, first convert its HDF5 file with [`scripts/python/getSpikesProbedNeurons.py`](../scripts/python) and `getSpikesHistory.py`.

Times are in simulation timesteps (0.1 ms each) unless stated otherwise.

## Contents and workflow

### `cpp/`: fast avalanche extraction (current code)

- `temporalOnly.cpp`: temporal avalanches, with threshold `tau` (in timesteps).
- `spatiotemporal.cpp`: spatiotemporal avalanches, with `tau = 50` timesteps (5 ms, about the mean ISI) and `radius = 8` grid units by default.

Both read a CSV in the `allSpikeTime.csv` format and write one row per avalanche (single-spike avalanches removed) to `./output/`, with columns `ID,StartRow,EndRow,StartT,EndT,Width,TotalSpikes`. Build and run with:

```sh
g++ -O3 -march=native -flto -funroll-loops spatiotemporal.cpp -o spatiotemporal
mkdir -p output
./spatiotemporal
```

The input directory, file name, `tau`, and `radius` are set near the top of each file and in `main()`; edit them before compiling. Both programs include `<bits/stdc++.h>`, so they need GCC (not Clang/Apple's default compiler). `tqdm.h` is a third-party progress-bar header. See issue #26 for performance work on these programs.

### `TestCases/`: synthetic test data

Python scripts that generate spike files with a known number of avalanches, in the same format as `allSpikeTime.csv`, to check that the avalanche programs find what they should. See [`TestCases/README.md`](TestCases/README.md).

### `python/FigureGeneration/`: plots of avalanche results

Scripts that read the output of the `cpp/` programs:

- `plotAvalanche.py`: log-log plot of avalanche size vs. probability.
- `plotMidSizedAvalancheProximity.py`: histogram of how close mid-sized avalanches are to the start and end of bursts.
- `burstRasterPlot_2dwnoise_final.py`: raster plot of one burst, showing the avalanches in and around it. Requires a per-spike avalanche `.txt` export, which the current C++ programs do not generate by default (their text-export blocks are commented out); the summary CSV is insufficient.

Input and output paths, and the burst boundaries for the raster plot, are hard-coded at the top of each script; edit them before running.

### `python/avalanche_and_burst_analysis_2.0/`: notebooks on bursts and their precursors

A numbered series of Jupyter notebooks (2019) that extract spike data, look at spike activity before and after bursts, train classifiers to predict bursts, and make burst movies. Run them in numerical order; most of them start with a cell of file paths that must be updated first.

| Notebooks | What they do |
|---|---|
| `01`–`04` | Extract time and location of spikes from the HDF5 file, explore pre-burst vs. non-burst spike windows (widths, spatial extent), and train ML models (decision trees, random forest, SVM, MLP) to predict bursts. |
| `05` | Write `neurons.csv` (neuron x, y), `allSpikeTime.csv`, and `allSpikeTimeCount.csv` from the HDF5 file. |
| `06`–`11` | Plot spike sequences and histograms before and after bursts, for all neurons and for non-starter (not endogenously active) neurons only. |
| `12` | Remove avalanches that are part of bursts, leaving the non-burst avalanches. |
| `13_extract_spatiotemporal_avalanches/` | Earlier C++ spatiotemporal avalanche extraction (`g++ -O2 -std=c++11 extract_spatiotemporal_avalanches.cpp -o st_avals`); superseded by `cpp/spatiotemporal.cpp`. |
| `14` | Animate a burst and save it as an MP4. |

`utils.py` holds the sequence-extraction and plotting functions the notebooks import; update the `sys.path` line in each notebook to point to this directory.

### `python/`: earlier Python avalanche code (2018)

- `clustering.py`, `clustering1.py`: spatiotemporal clustering of `allSpikeTime.csv` into avalanches, writing avalanche sizes to `<input>_size.csv`. Run as `python clustering.py allSpikeTime.csv`. These are much slower than the C++ programs; issue #1 is about replacing them.
- `SpikeData.py`: `Spike` and `Avalanche` classes used by the clustering scripts.

### `matlab/`: earlier MATLAB avalanche code (2018)

- `getAvalanches.m`: temporal avalanches from `allSpikeTimeCount.csv`, using the mean ISI as the threshold; writes `allAvalanche.csv`, and `allAvalBurst.csv` for avalanches large enough to count as bursts.
- `getNonBurstAvals.m`: extracts the spikes of avalanches between bursts.
- `readavalanches.m`: reads an avalanche CSV into vectors of start times, lengths, and spike counts.
- `avalancheplot.m`: log-log and semilog plots of the avalanche size distribution, with power-law and exponential fits.

## Requirements

- C++: GCC with C++17 support; compile the current `cpp/` programs with `-std=c++17`.
- Python: `numpy`, `pandas`, `matplotlib`, `h5py`, `scikit-learn`, `tqdm`, and Jupyter for the notebooks.
- MATLAB: base MATLAB only (`avalancheplot.m` fits lines to log-transformed data with `\`).

## Contributing

Before changing code here, read the [Contributing Guide](../CONTRIBUTING.md), which covers our coding conventions and style guide.
