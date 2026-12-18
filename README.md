# LC3 UVM Functional Verification

UVMF-based verification of a pipelined LC3 processor (ECE 748 project).

## Interactive explorer

A single-page, clickable map of the pipeline and the UVMF bench: stages, wires, agents, predictors, scoreboards, tests, an instruction decoder and a cycle-by-cycle stepper.

- **[Open the explorer in your browser](https://htmlpreview.github.io/?https://github.com/MaharshiOzaOG/LC3-UVM-Functional-Verification/blob/claude/project-thread-mzh0fk/docs/lc3_uvmf_explorer.html)** (no download needed)
- File: [`docs/lc3_uvmf_explorer.html`](docs/lc3_uvmf_explorer.html)

The preview link points at the `claude/project-thread-mzh0fk` branch. After the pull request merges, change `claude/project-thread-mzh0fk` in the link to `main`.
If you enable GitHub Pages (Settings > Pages > deploy from `main`, folder `/docs`), the page will also be served at `https://maharshiozaog.github.io/LC3-UVM-Functional-Verification/lc3_uvmf_explorer.html`.

## Layout

- `uvmf_template_output/project_benches/lc3/` testbench top, tests, sequences, RTL (encrypted)
- `uvmf_template_output/verification_ip/` interface and environment packages
- `yaml/` UVMF generator inputs
