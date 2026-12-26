# Automated Electrochemistry Lab — Ender-3 + PalmSens with PyironFlow

Master's thesis project at **BAM (Bundesanstalt für Materialforschung und -prüfung), Berlin**: a low-cost automated electrochemistry workstation that couples the XYZ motion of a **Creality Ender-3** 3D printer with a **PalmSens potentiostat**, orchestrated as reproducible **PyironFlow** workflows.

The goal is to replace repetitive manual electrode positioning and measurement with a scripted, calibrated and traceable workflow: the printer moves the electrode to defined positions and heights, the potentiostat runs the electrochemical measurement, and every step is captured as a workflow node so experiments can be repeated, inspected and shared.

## What it does

- **Printer motion control** — drives the Ender-3 gantry to programmed XY positions and Z heights, including homing / return-to-home routines, so measurements can be taken at multiple positions and immersion depths without manual repositioning.
- **Potentiostat integration** — runs PalmSens measurements (cyclic voltammetry, open-circuit potential, chronoamperometry) synchronized with printer movements.
- **Workflow orchestration** — motion and measurement steps are implemented as **PyironFlow / pyiron nodes**, turning a notebook experiment into a directed, reusable workflow with explicit inputs and outputs.
- **Calibration and validation** — dedicated sanity-check and demo scripts (`workflow_move_sanity.py`, `real_printer_demo.py`, printer control-panel notebook) verify movement and measurement behaviour before a full run.
- **Analysis notebooks** — plotting notebooks for CV (`plot_cv.ipynb`), OCP (`plot_ocp.ipynb`) and chronoamperometry (`plot_chronoamperometry.ipynb`) visualize the recorded data.
- **FAIR-oriented practice** — a pinned conda environment (`pyironflow_env.yml`), version-controlled workflows and stored outputs/screenshots make runs reproducible and auditable rather than dependent on one operator's memory.

## Screenshots

Workflow and setup screenshots from the lab are in [`Screenshots/`](Screenshots/), for example:

![Workflow screenshot 1](Screenshots/Screenshot%20(1).png)

![Workflow screenshot 2](Screenshots/Screenshot%20(2).png)

## Architecture

```text
PyironFlow workflow (pyiron_nodes/, pyironflow/)
        |
        +-- Printer nodes ----> Ender-3 (XYZ motion, homing, heights)
        |
        +-- PalmSens nodes ---> PalmSens potentiostat (CV / OCP / CA)
        |
        +-- Outputs ----------> output/, electrochem_measurement_workflow/
                                analysis notebooks (plot_cv / plot_ocp / plot_chronoamperometry)
```

## Repository layout

```text
printer/                                   Ender-3 motion control
palmsens/                                  PalmSens potentiostat control
pyiron_nodes/, pyironflow/                 PyironFlow workflow nodes
scripts/                                   helper scripts
electrochem_measurement_workflow/          stored workflow state / recovery data
palmsens_printer_integrated with heights.ipynb   integrated motion + measurement at set heights
pyiron_node_printer_movements.ipynb        printer movement as workflow nodes
pyiron_node_printer_movement with palmsens.ipynb integrated node workflow
printer_control_panel.ipynb                manual control / calibration panel
plot_cv.ipynb, plot_ocp.ipynb,
plot_chronoamperometry.ipynb               result plotting
real_printer_demo.py                       hardware demo
workflow_move_sanity.py                    movement sanity check
pyironflow_env.yml                         pinned conda environment
Screenshots/                               lab / workflow screenshots
output/                                    experiment outputs
```

## Getting started

> This code drives real hardware. Run the sanity checks first, keep the printer's travel area clear, and verify homing before starting an automated sequence.

```bash
conda env create -f pyironflow_env.yml
conda activate pyironflow_env
```

Then, with the Ender-3 and PalmSens connected:

1. Run `workflow_move_sanity.py` to verify printer movement.
2. Open `printer_control_panel.ipynb` for manual positioning and calibration.
3. Run the integrated workflow in `palmsens_printer_integrated with heights.ipynb` or the PyironFlow node notebooks.
4. Plot results with `plot_cv.ipynb`, `plot_ocp.ipynb` or `plot_chronoamperometry.ipynb`.

## Tech stack

- Python, Jupyter notebooks
- PyironFlow / pyiron (workflow management)
- PalmSens potentiostat (electrochemical measurements)
- Creality Ender-3 (XYZ positioning)
- Conda environment pinned in `pyironflow_env.yml`

## Status and honesty note

This repository is the integrated final version of the thesis code (August 2025): printer movements, PalmSens measurements and the combined workflow in one place, with the environment file needed to recreate the setup. It is research code written for a specific lab setup — serial ports, positions, heights and calibration values must be adapted to your own hardware, and no performance or accuracy figures are claimed beyond what the notebooks and screenshots in this repository show.
