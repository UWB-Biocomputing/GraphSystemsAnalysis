# GitHub Copilot instructions for GraphSystemsAnalysis

The instructions for AI assistants in this repository are in [AGENTS.md](../AGENTS.md) at the repository root, and the full conventions are in [CONTRIBUTING.md](../CONTRIBUTING.md). Follow both. The essentials, for tools that don't read those files:

- Read the `README.md` of the directory you're working in first; it gives that analysis's inputs, workflow, and outputs.
- MATLAB: camelCase, 4-space indent, functions end with `end`, help block after the `function` line listing inputs, outputs (including files written), and units.
- Python: PEP 8 (snake_case), NumPy-style docstrings, type hints, `pathlib`, `argparse` in `main()`.
- C++: Graphitti style via the repository's `.clang-format`; C++17; no `<bits/stdc++.h>`.
- Spike times are in 0.1 ms timesteps (bins are usually 10 ms = 100 timesteps). Graphitti neuron IDs are zero-based; MATLAB indexing is one-based. State units and index base in every header comment.
- Pass file paths as arguments; never hard-code them. Never modify simulation output in place or silently overwrite results.
- Don't restyle or rename code outside the task, don't edit third-party code (`cereal/`, `str2doubleq/`, `tqdm.h`), and don't commit data, binaries, or notebook outputs.
- Update the directory's `README.md` when you change what its code does, reads, or writes.
