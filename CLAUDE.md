# CLAUDE.md

## What this is

C++17 tools from "Converting Depth Images and Point Clouds for Feature-based
Pose Estimation" (Lösch, Sastuba, Toth, Jung, IROS 2023,
doi:10.1109/IROS55552.2023.10341758, arXiv:2310.14924). Depth or range images
are converted into derived grey images (Flexion images, the paper's method,
and Bearing Angle images, the baseline) on which classical feature detectors
(AKAZE, ORB, SIFT, SURF) can be used. The repository contains the conversion
library and command-line tools; it does **not** contain the visual-odometry
code or the ORB-SLAM3 setup used for the paper's tables.

## Build

Dependencies: CMake, Ninja, a C++17 compiler, OpenCV 4 (with contrib and
nonfree for SURF), Eigen, Boost; the rest (fmt, CLI11, taskflow, doctest, GSL,
rang, nonius) is vendored in `third_party/`.

```bash
./scripts/ci/normal_build.bash      # configure + ninja + ctest, env-configurable
# or by hand
mkdir build && cd build && cmake .. -G Ninja -DOpenCV_DIR=/usr/local/lib/cmake/opencv4 \
  && ninja dependencies && cmake . && ninja && ctest -R "test_|fail_"
```

`WITH_AVX2=ON` is the default in `normal_build.bash` (binary needs an AVX2 CPU).

## Run

```bash
depth2x -c intrinsic.txt -t pinhole-range -m pinhole [-f 0] -i range/img{:04d}_0.png -s 1 -e 3 \
    flexion --output flexion_{:04d}.png               # Flexion 3x3
depth2x ... flexion_nxn --neighbors 2 --output ...    # Flexion 5x5 (n = 2k+1)
depth2x ... bearing --horizontal h_{:04d}.png --vertical v_{:04d}.png ...
depth_filter median-blur|bilateral ...                # noise removal
feature_extractor / keypoint_plotter / feature_performance   # analysis tools
```

`-f 0` writes 8-bit images (the paper evaluates on 8-bit). Intrinsic file:
`<w> <h>` / `<fx> _ <cx>` / `_ <fy> <cy>` / ignored line. Sample data with
scripts in `examples/` (Zhang = Multi-FoV frames as `.depth` text, blender,
kinect, laserscan).

## Architecture

- `src/include/sens_loc/` + `src/lib/`: header-mostly library
  (`conversion/` depth→range/bearing/flexion/curvature, `camera_models/`
  pinhole and equirectangular, `math/`, `preprocess/`, `analysis/`, `io/`).
- `src/apps/`: CLI tools (`depth2x`, `depth_filter`, `feature_extractor`,
  `keypoint_plotter`, `feature_performance`), batch-parallel via taskflow.
- `src/unittest/` (doctest) and `src/test/` (shell-script CLI tests run by ctest).

## Docker

- Upstream `Dockerfile` (kept unchanged): Ubuntu 22.04, builds OpenCV 4.3.0 +
  contrib (nonfree) from source, builds the project and runs the tests in the
  `project` stage; the `final` stage only ships `depth2x` and `depth_filter`.
- `docker/Dockerfile.demo` (replication): layered on the `project` stage, adds
  Python OpenCV 4.5.5 and `docker/demo/`:
  - `run_demo.sh` — A: ctest; B: bundled Multi-FoV frames → range PNG
    (checked against `examples/Zhang/range_backup`), Flexion/BA conversion,
    brightness/contrast statistics; C (if the Multi-FoV dataset is mounted at
    `/data/fov`): 2500-frame conversion and a re-implemented simple VO
    (`simple_vo.py`) compared with Tables I/II (`compare_vo.py`).
  - `fov_depth_to_range.py` — vectorised copy of `examples/Zhang/scripts/convert_raw_to_img.py`.

```bash
docker build --target project -t osrr/rlsch__depth-conversions:project .
docker build -f docker/Dockerfile.demo -t osrr/rlsch__depth-conversions:demo .
docker run --rm --cpus=3 osrr/rlsch__depth-conversions:demo
docker run --rm --cpus=3 -v <fov>:/data/fov:ro osrr/rlsch__depth-conversions:demo
```
