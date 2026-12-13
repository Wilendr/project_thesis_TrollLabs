# project_thesis_TrollLabs

Code, data and test videos for the specialization project (TMM4560, Fall 2026) at the
Department of Mechanical and Industrial Engineering, NTNU — carried out at TrollLabs.

**Authors:** William Endresen, Marius Trepekunas
**Supervisor:** Martin Steinert · **Co-supervisor:** Sindre Nogva Vik

The project explores in-pipe methods for detecting and locating leaks in water pipes:
pressure measurement with a balloon isolation module, vibration (accelerometer) sensing,
and thermal (IR) imaging.

## Repository structure

```
code/
  simulation/   Balloon leak model, solved with Euler's method (dt = 0.001 s)
  firmware/     Microcontroller code for the pressure and vibration sensors
  analysis/     Scripts for time series, peak-vs-flow plots and spectrograms
  gui/          Live pressure plotter used during testing
data/           Raw measurements (CSV) from the tests
videos/
  pressure/     Balloon module tests (air, water, final tests)
  vibration/    Vibration tests on the PC pipe
  ir/           IR camera runs inside the pipe
cad/            Models for the 3D-printed parts (STL/STEP)
```

## Videos

| File | Test | Thesis reference |
|------|------|------------------|
| `videos/pressure/...mp4` | ... | Section ... |
| `videos/vibration/...mp4` | ... | Section ... |
| `videos/ir/...mp4` | ... | Section ... |

Larger videos are attached to the [Releases](../../releases) page instead.

## Running the code

```bash
pip install -r requirements.txt
python code/simulation/<script>.py
```

## Citation

If you use this material, please cite the project report:
Endresen, W. & Trepekunas, M. (2026). *<Thesis title>*. Specialization project, NTNU.
