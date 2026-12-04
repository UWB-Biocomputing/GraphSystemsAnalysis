# Instructions for AI coding assistants

This file tells AI coding assistants (Claude Code, GitHub Copilot, Codex, Cursor, and others) how to work in this repository. People should read [CONTRIBUTING.md](CONTRIBUTING.md) instead; this file summarizes it and adds facts an assistant needs.

## About this repository

GraphSystemsAnalysis holds research code from the UW Bothell Intelligent Networks Laboratory for analyzing the output of simulations run with [Graphitti](https://github.com/UWB-Biocomputing/Graphitti) (and its predecessor, BrainGrid): spiking activity in simulated cortical cultures (bursts, avalanches, STDP, machine learning on burst precursors) and emergency services communication system (ESCS) simulations.

- Languages: mostly MATLAB, then Python (scripts, Jupyter notebooks, PyTorch Geometric), with a few standalone C++ programs and MATLAB MEX files.
- Each top-level directory is a separate analysis; its `README.md` explains its inputs, workflow order, and outputs. **Read the README of the directory you're working in before changing code there.**
- There is no build system, test suite, or CI. Simulation data is not in the repository; it lives on lab file servers and is often tens of gigabytes.
- Much of the code was written by students over many years, in varying styles. Some of it has hard-coded paths or is known to be broken; the directory READMEs note this.

## Conventions

Follow the [coding conventions](CONTRIBUTING.md#coding-conventions) and [style guide](CONTRIBUTING.md#style-guide) in CONTRIBUTING.md for all new and changed code. The rules most often missed:

- **MATLAB:** camelCase names, 4-space indentation, every function ends with `end`, and a help comment block directly after the `function` line in the format CONTRIBUTING.md gives (H1 line, syntax, inputs, outputs including files written, author, update history). Use `h5read`, `readmatrix`, `writematrix`, `histcounts`, and `fullfile`, not `hdf5read`, `csvread`, `csvwrite`, `hist`, or path concatenation with `'/'`.
- **Python:** PEP 8 (snake_case functions and variables), NumPy-style docstrings, type hints, `pathlib`, and `argparse` in a `main()` guarded by `if __name__ == "__main__":`. Format with `ruff format --line-length 100`.
- **C++:** Graphitti's style (3-space indentation, camelCase, braces always, 100-column lines); format with `clang-format -i` using the repository's `.clang-format`. C++17, standard headers only (never `<bits/stdc++.h>`).
- **All languages:** lines of at most 100 characters; spaces, not tabs; pass file paths as arguments instead of hard-coding them; name tunable numbers instead of embedding them in calculations.

## Domain facts to get right

These cause most bugs in this code. State units and index base in every header comment and docstring you write.

- **Time:** Graphitti's simulation timestep is 0.1 ms. Spike times in output files are in timesteps. The `spikesHistory` dataset and most binned analyses use 10 ms bins (100 timesteps). Older Ratime code works in seconds of simulated time.
- **Neuron IDs:** Graphitti writes zero-based neuron (vertex) IDs; MATLAB arrays are one-based. Convert in exactly one place, near where data is read, and document which base each function uses.
- **Layout:** most neural simulations here have 10,000 neurons on a 100 × 100 grid, and code computes (x, y) from the neuron ID. Don't assume this in new code; read the size from the data or take it as an argument.
- **HDF5 layout:** recent Graphitti writes one `Neuron_N` dataset per neuron. Most MATLAB code expects the older BrainGrid datasets `spikesProbedNeurons` and `spikesHistory`, which `scripts/python/getSpikesProbedNeurons.py` and `getSpikesHistory.py` add to the file.
- **`h5dir` convention:** many MATLAB functions take `h5dir`, the HDF5 file's path without `.h5`; they read `<h5dir>.h5` and write intermediate CSV files into the directory `<h5dir>/`.

## Things not to do

- Don't reformat, restyle, or rename code you weren't asked to change, including existing files whose names don't follow the conventions. Other code and lab members' notes refer to them by name. Keep changes focused on the task.
- Don't edit third-party code: `DataReorganization/C++/cerealSynapticWeightConverter/cereal/`, `ESCS/str2doubleq/`, and the `tqdm.h` files.
- Don't add data files, simulation output, build products (MEX binaries, executables), or Jupyter notebook outputs to commits.
- Don't write code that modifies simulation output files in place or silently overwrites existing results, unless that is what was asked for.
- Don't leave commented-out code or create numbered copies of files (`foo2.m`, `foo_new.py`); git keeps the history.
- Don't invent dataset names, file formats, or Graphitti behavior. If the code or a README doesn't tell you, ask.

## Checking your work

There are no automated tests, so say clearly what you did and didn't verify.

- Python: `python -m py_compile file.py` at a minimum; `ruff check file.py` if available. Run scripts on small inputs where possible.
- MATLAB: if MATLAB is available, run `checkcode('file.m')` and run the function on a small input.
- C++: compile with warnings on (`g++ -std=c++17 -Wall -Wextra`), and run `clang-format --dry-run file.cpp` to check formatting.
- Small test data: [`ESCS/test-data`](ESCS/test-data) for ESCS code, and the synthetic spike files generated by [`Avalanches/TestCases`](Avalanches/TestCases) for avalanche code.

## Documentation and workflow

- When you add or change code, scripts, inputs, or outputs in a directory, update that directory's `README.md` in the same change. When adding a top-level directory, add it to the Contents list in the main [README.md](README.md).
- Work on a feature branch named `issue-<number>-<short-description>`, never directly on `master`. Pull requests target `master` and use the template in `.github/pull_request_template.md`. See the [workflow](CONTRIBUTING.md#workflow) in CONTRIBUTING.md.
