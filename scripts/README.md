# Scripts

Standalone scripts for preparing simulation output for the analyses elsewhere in this repository.

## `python/`

### Converting recent Graphitti HDF5 output

Recent Graphitti releases record each neuron's spike times in its own HDF5 dataset (`Neuron_0`, `Neuron_1`, ...). Much of the MATLAB code in this repository, including the [`Bursts/`](../Bursts/matlab) workflow, expects the older BrainGrid layout instead. These two scripts add the older datasets to the HDF5 file. **They modify the input file in place**, so work on a copy if you want to keep the original unchanged.

- `getSpikesProbedNeurons.py <h5dir>` adds `spikesProbedNeurons`: a matrix with one column per neuron, holding that neuron's spike times (in timesteps), zero-padded to the length of the longest column.
- `getSpikesHistory.py <h5dir>` adds `spikesHistory`, intended to hold spike counts in 10 ms (100-timestep) bins. **Known bug:** it overwrites rather than sums counts from different timesteps in the same bin, so these are not correct bin totals. Fix the binning before using this output for analysis.

`<h5dir>` is the path of the HDF5 file without its `.h5` extension, for example:

```sh
python getSpikesProbedNeurons.py /CSSDIV/research/biocomputing/data/2025/tR_1.0--fE_0.90_10000
python getSpikesHistory.py /CSSDIV/research/biocomputing/data/2025/tR_1.0--fE_0.90_10000
```

Both assume 10,000 neurons, and `getSpikesHistory.py` assumes one 100 s epoch; edit the values at the top of each function for other simulations.

### Other scripts

- `getNeuronTypes.py`: reads a GraphML network file and writes a CSV with, for each neuron, whether it is endogenously active, excitatory, or inhibitory. The input and output paths are hard-coded; edit them before running. (As written, the function uses the variable `graph_file` set in the `__main__` block rather than its `file_name` argument.)
- `graphScript.py -f <file.xml>`: writes each matrix in a simulator XML output file to a text file under `graphs/` and plots it with gnuplot (the default, using `gnuplotScript.cfg`) or R (`-r`, using `rScript.R`). Those plotting scripts are not in this repository.

## Requirements

Python with `h5py`, `numpy`, and `pandas`.

## Contributing

Before changing code here, read the [Contributing Guide](../CONTRIBUTING.md), which covers our coding conventions and style guide.
