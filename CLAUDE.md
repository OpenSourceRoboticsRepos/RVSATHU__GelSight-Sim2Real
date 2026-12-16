# CLAUDE.md

## What this is

Code for Chen et al., "Bidirectional Sim-to-Real Transfer for GelSight Tactile Sensors With CycleGAN"
(IEEE RA-L 7(3), 2022). A CycleGAN (unmodified junyanz/pytorch-CycleGAN-and-pix2pix, not included here)
translates GelSight-like tactile images Sim->Real and Real->Sim. This repo holds the parts around it: a
Tacto-based simulator for the authors' "THUsight" sensor, dataset split scripts, and the Real2Sim
depth-reconstruction evaluation. No trained generator weights are released; the depth evaluation uses
Real2Sim images that the authors already produced and bundled.

## Layout

- `simulation_tacto/` - modified Tacto (`tacto/`: pyrender depth, DoG filtering of the deformation in
  `sensor.py`, Phong shading in `phong_shading.py`), `conf/` (Hydra config, sensor config
  `config_thusight.yml`, background image), `objects/` (18 indenter URDF + STL, THUsight sensor),
  `generate_simulation_images.py` (pybullet GUI + pybulletX SimulationThread; writes `18class/rgb/<obj>/N.png`).
- `data_processing_scripts/` - split simulated/real images into train/val/test and gather a CycleGAN set.
- `depth_reconstruction/` - `calibrate_and_quantitatively_compare_depth.py` (entry point): ball-indent
  calibration -> RGB->gradient LUT (`calibration.py`, from GelSlim 3.0) for Real and Real2Sim images,
  LUT matching + `fast_poisson.py` depth, RMSE against analytic GT (`quantitative_depth.py`) for triangle,
  prism, sphere, large_sphere at 0.25/0.5/0.75/1.0 mm. `quantitative_real_gan/`: `*_real.png` real images,
  `*.png` Real2Sim images. `real|sim/calib_res.txt`: stored ball centres/radii (rewritten by the script).
- Full dataset (real A / sim B) is on Google Drive (README link); not needed for the demos.

## Run (upstream)

`cd depth_reconstruction && python calibrate_and_quantitatively_compare_depth.py` (opens OpenCV windows,
press Esc per calibration image; writes `real|sim/cali_table/` and `result/`).
`cd simulation_tacto && python generate_simulation_images.py` (pybullet GUI).

## Docker (replication)

- `Dockerfile` (`python:3.8-slim-bookworm`, CPU only, OSMesa for pyrender): numpy 1.23.5, scipy 1.10.1,
  opencv-python-headless 4.7, pybullet 3.2.5, pybulletX 0.4.1, hydra-core 1.1.2, urdfpy 0.0.22 (networkx
  2.2), pyrender 0.1.45 + pyglet 1.5.27 + libglu1-mesa, then PyOpenGL 3.1.7 (`--no-deps`, OSMesa support).
  Runs as user `demo`.
- `docker/run_demo.sh` (CMD) - runs `DEMO_PARTS` ("depth sim"), outputs in `DEMO_OUT` (default mktemp),
  prints `[demo] RESULT: PASS|FAIL`.
- `docker/run_depth_demo.py` - copies `depth_reconstruction/` to the output dir, stubs cv2 GUI calls
  (waitKey returns Esc), runs the upstream script with `runpy`, prints per-contact RMSE Real vs Real2Sim.
  PASS: 16 finite comparisons and mean Real2Sim RMSE < mean Real RMSE. ~5 min (LUT smoothing ~3 min each).
- `docker/sim_demo.py` - headless rewrite of `generate_simulation_images.py` main loop (pybullet DIRECT,
  stepping in main thread, no GUI); `SIM_OBJECTS`, `SIM_IMAGES` (default 6), `SIM_SEED`.

```bash
docker build -t gelsight-sim2real:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void gelsight-sim2real:demo
docker run --rm -v "$PWD/out:/out" -e DEMO_OUT=/out -e DEMO_PARTS=sim -e SIM_OBJECTS="torus wave" gelsight-sim2real:demo
```
