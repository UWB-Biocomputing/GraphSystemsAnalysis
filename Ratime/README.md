# Rate vs. Time Analysis

This code analyzes aggregate network activity over the course of a simulation of developing cortical cultures: firing rates in equal time bins (rate vs. time), burstiness, and the growth of each neuron's connectivity radius. It also makes the standard set of figures for a single simulation and for sweeps over simulation parameters.

This is the oldest code in the repository. It was written for the BrainGrid simulator (Graphitti's predecessor) and its XML output, with time measured in seconds of simulated time.

## Inputs

- A BrainGrid **XML state output file** (`stateoutfile`), which holds the firing rate history, radii history, burstiness history, neuron locations, neuron types, and starter (endogenously active) neurons as matrices. These are read with the `readMatrix` MEX function from [`DataReorganization/C++/readMatrix`](../DataReorganization/C++/readMatrix), which must be compiled and on the MATLAB path.
- Or the same data in **HDF5** form, read with `hdf5read` by `izhspikes.m` and `examples/batch_h5.m`.

## Contents

[`matlab/Contents.m`](matlab/Contents.m) and [`matlab/examples/Contents.m`](matlab/examples/Contents.m) describe each file. In summary:

### `matlab/`: general functions

- Rate vs. time: `ratime` (per neuron) and `sumratime` (summed over neurons) bin spike times and plot firing rate vs. time.
- Raster and spatial plots: `plot_channels` (raster plot), `plotradii` (connectivity radii as circles on the 2D layout), `plotrates` (firing rates as circles), `hist_nconnect` (histogram of the number of connections per neuron).
- Burstiness: `burstiness` plots the burstiness index over time.
- Summary statistics, for parameter sweeps: `calc_afrate` (average firing rate in two late periods of the simulation, also normalized by the target rate `tR`), `calc_aburst` (average burstiness index), `calc_fraction` (fraction of neurons whose connectivity radius has stabilized), and `calc_mradii` (mean and variance of final radii for inhibitory and starter neurons).
- `izhspikes`: raster, population activity, and autocorrelation plots for an Izhikevich-neuron simulation.

### `matlab/examples/`: specific analyses

Scripts and functions that use the general functions to produce the figures for particular studies; they are unlikely to work "off the shelf" and are mainly useful as examples (issue #4 is about cleaning them up).

- `growth2`: the main single-simulation figure set: raster plot, radii and firing rate histories, final radii and rates on the spatial layout, and burstiness. `growth2a`–`growth6` make further figures (radius growth history, threshold voltage relationships, firing rate and inter-burst interval distributions).
- `batch` (XML) and `batch_h5` (HDF5): take one simulation path without its extension and produce that simulation's figure set. The parameter-sweep loops in both files are commented out.
- `ca_batch`, `cb_batch`, `cf_batch`: parameter response diagrams of average firing rate, burstiness, and stable-radius fraction across `tR` and `fE`.
- `radiimovie`: movie of connectivity radius growth.

Some files described in `Contents.m` (for example, `burstiness2.m`, `ca100_batch.m`, `cb100_batch.m`) are not in the repository.

## Requirements

- MATLAB, and a compiled `readMatrix` MEX function for XML input.
- Signal Processing Toolbox for the spectrogram in `examples/growth4.m`.
- Statistics and Machine Learning Toolbox for `normfit` and `normplot` in `examples/growth5.m`.

## Contributing

Before changing code here, read the [Contributing Guide](../CONTRIBUTING.md), which covers our coding conventions and style guide.
