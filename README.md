# project_thesis_TrollLabs

Test videos, photos and CAD models for the specialization project (TMM4560, Fall 2026) at the
Department of Mechanical and Industrial Engineering, NTNU — carried out at TrollLabs.

**Authors:** William Endresen, Marius Trepekunas
**Supervisor:** Martin Steinert · **Co-supervisor:** Sindre Nogva Vik

The project explores in-pipe methods for detecting and locating leaks in water pipes:
pressure measurement with a balloon isolation module, vibration (accelerometer) sensing,
and thermal (IR) imaging. The repository is organised by sensing method.

![Repository structure](docs/repository_structure.png)

## Repository structure

```
project_thesis_TrollLabs/
├── pressure/                 Balloon isolation module – pressure-based leak detection
│   ├── CAD/                  2 STEP models: axle (first and revised version)
│   ├── photos/               9 photos: seals, balloons, device placement, hole samples
│   └── videos/               26 videos: proof of concept, three test iterations,
│                             ground-truth leaks, seal and compressor tests
├── vibration/                Accelerometer-based leak detection
│   ├── CAD/                  1 STEP model: vibrator assembly with motor
│   └── videos/               4 videos: vibration test and spectrograms (motor pos. 1–3)
├── IR/                       Thermal (IR) camera inside the pipe
│   ├── photos/               6 photos: setup/result and camera view for each damage type
│   └── videos/               2 videos: IR view of a crack and a hole
├── docs/                     Repository structure diagram (PNG + SVG)
├── .gitignore
└── README.md
```

File names follow the pattern `<method>_<test/iteration>_<damage type>`, so the damage case
for each recording can be read directly from the name.

## Contents by method

### Pressure (`pressure/`)

**Videos (`pressure/videos/`)**

| Group | Files | What it shows |
|-------|-------|---------------|
| Proof of concept | `pressure_test_proof_of_concept_no_damage.mp4`, `..._hole.mp4` | First test of the balloon module, intact pipe vs. hole |
| First iteration | `pressure_test_first_iteration.mp4`, `..._no_damage.mp4`, `..._crack.mp4`, `..._holes.mp4` | No damage, crack and holes |
| Second iteration | `pressure_test_second_iteration_no_damage.mp4`, `..._crack.mp4`, `..._covered__hole.mp4`, `second_iteration_leak.mp4` | No damage, crack, covered hole |
| Third iteration | `pressure_test_third_iteration_no_damage.mp4`, `..._4mm_circular.mp4`, `..._6mm_circular.mp4`, `..._8mm_circular.mp4` | Circular holes of 4, 6 and 8 mm |
| Pressurised leak | `pressurized_leak_4mm_circular.mp4` | 4 mm circular hole under pressure |
| Ground truth – longitudinal | `ground_truth_{10,20,30,50}mm_longitudinal.mp4` | Longitudinal cracks, 10–50 mm |
| Ground truth – transverse | `ground_truth_{30,60,90,120,150}deg_transverse.mp4` | Transverse cracks, 30°–150° |
| Components | `leaking_seal.mp4`, `compressor_test.mp4` | Seal leakage and compressor test |

**CAD (`pressure/CAD/`):** `axle.step` (first version), `axle_new.step` (revised version).

**Photos (`pressure/photos/`):** `broken_balloon`, `plastically_deformed_balloon`,
`degraded_seal_1–3`, `pressure_line_seal`, `circular_hole_samples`,
`device_default_placement`, `device_shifted_placement`.

### Vibration (`vibration/`)

**CAD (`vibration/CAD/`):** `vibrator_assembly.step` – vibrator assembly including the motor.

**Videos (`vibration/videos/`)**

| File | What it shows |
|------|---------------|
| `vibration_test.mp4` | Full vibration test run (~4 min) |
| `spectrogram_moveMotor_pos1.mp4` – `pos3.mp4` | Spectrograms with the vibration motor at positions 1, 2 and 3 |

### IR (`IR/`)

| Damage type | Setup and result | Camera view | Video |
|-------------|------------------|-------------|-------|
| Hole | `IR_setup&result_hole.PNG` | `IR_view_hole.PNG` | `IR_view_hole.mp4` |
| Crack | `IR_setup&result_crack.PNG` | `IR_view_crack.PNG` | `IR_view_crack.mp4` |
| Covered hole | `IR_setup&result_covered_hole.PNG` | `IR_view_covered_hole.PNG` | – |

STEP files open in Fusion 360, SolidWorks, FreeCAD and most other CAD tools.

## Citation

If you use this material, please cite the project report:
Endresen, W. & Trepekunas, M. (2026). *<Thesis title>*. Specialization project, NTNU.
