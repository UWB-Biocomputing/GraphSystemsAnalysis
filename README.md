[![DOI](https://zenodo.org/badge/153203376.svg)](https://zenodo.org/badge/latestdoi/153203376)

# GraphSystemsAnalysis

A repository with code to analyze data from simulations of graph-structured systems, such as development in
cultures of dissociated cortical neurons or interactions in emergency services communications systems. In particular, this code targets systems that produce spatiotemporal point processes, i.e., events at discrete points in time at either or both of graph vertices or graph edges. This code is primarily used by the
[UW Bothell Intelligent Networks Laboratory](http://depts.washington.edu/biocomp/). See the
[Graphitti simulator](https://github.com/UWB-Biocomputing/Graphitti) and [Workbench
provenance system](https://github.com/UWB-Biocomputing/WorkBench) repositories for
the other components of our research infrastructure.

## Contents

* __Avalanches.__ Code to identify event avalanches from spatiotemporal point processes in graphs, based both
  on event times and on event times and vertex locations combined.
* __Bursts.__ Code to analyze whole-graph bursts, identified either from aggregated
  network event timing characteristics or from avalanches.
* __DataReorganization.__ Code to read and write different file formats, extract subsets
  of data, etc.
* __ESCS.__ Code to analyze the results of ESCS simulations.
* __GNN.__ Graph neural network training and interpretability (GNNExplainer) for
  identifying pre-burst network states.
* __ML.__ Machine learning code.
* __Ratime.__ Code to analyze aggregate graph event behaviors, i.e., event counts
  within equal time bins (and therefore event rate versus time).
* __STDP.__ Code to analyze synaptic weight changes in simulations with spike-timing
  dependent plasticity.
* __scripts.__ Miscellaneous scripts to do various tasks.

Most directories have a `README.md` describing what their code does, what data it
expects, and the order in which to run it. Start there when you're working in a
directory.

## Code of Conduct

This project and everyone participating in it is governed by the [Intelligent Networks Laboratory Code of Conduct](https://github.com/UWB-Biocomputing/Graphitti/blob/master/CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Contributing

Please read the [Contributing Guide](CONTRIBUTING.md) before you change any code. It covers:

* the [workflow](CONTRIBUTING.md#workflow) for issues, branches, and pull requests;
* the [coding conventions](CONTRIBUTING.md#coding-conventions) that all code here
  follows: documenting inputs, outputs, units, and index base; handling data files;
  reproducibility;
* the [style guide](CONTRIBUTING.md#style-guide) for
  [MATLAB](CONTRIBUTING.md#matlab), [Python](CONTRIBUTING.md#python), and
  [C++](CONTRIBUTING.md#c);
* how to [document your work](CONTRIBUTING.md#documenting-your-work) in each
  directory's README.