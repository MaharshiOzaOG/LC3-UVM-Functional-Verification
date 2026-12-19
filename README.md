# LC3 UVM Functional Verification

UVMF-based verification of a pipelined LC3 processor (ECE 748 project).

## Interactive explorer

A single-page map of the UVMF testbench only (no design internals): how the DUT is wired to the agents, how tests and sequences work, how each stage is checked, plus a browsable summary and code for every testbench file.

- **[Open the explorer in your browser](https://htmlpreview.github.io/?https://github.com/MaharshiOzaOG/LC3-UVM-Functional-Verification/blob/claude/project-thread-mzh0fk/docs/lc3_uvmf_explorer.html)** (no download needed)
- File: [`docs/lc3_uvmf_explorer.html`](docs/lc3_uvmf_explorer.html)

This page lives on the `claude/project-thread-mzh0fk` branch and is not merged into `main`, so the link above points at that branch.

## Layout

- `uvmf_template_output/project_benches/lc3/` testbench top, tests, sequences, RTL (encrypted)
- `uvmf_template_output/verification_ip/` interface and environment packages
- `yaml/` UVMF generator inputs
