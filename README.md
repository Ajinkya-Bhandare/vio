# VIO — TUM VI (`dataset-room4_512_16`)

Visual-Inertial Odometry (VIO) project using the TUM VI benchmark (`dataset-room4_512_16.bag`).

## Goal

Estimate the 6-DoF sensor trajectory using **camera + IMU only**, and evaluate accuracy against the motion-capture (mocap) ground truth.

## Dataset

- **Dataset:** TUM VI — `dataset-room4_512_16.bag` (~2.3 GB ROS 1 bag, kept local and not committed to this repository)
- **Expected Streams:**
  - Stereo grayscale cameras (`cam0` / `cam1`, 512×512, ~20 Hz)
  - IMU (`/imu_raw/Imu`, ~200 Hz)
  - Mocap ground-truth pose (~120 Hz)
- **Calibration Needed:** Camera intrinsics (equidistant / KB4), camera–IMU extrinsics & time offset (`td`), IMU noise densities, and mocap-to-IMU transform (`T_M_B`) from the TUM VI calibration files.

## Initial Plan

1. **Setup & Caching:** Inspect bag topics with `rosbags`, acquire calibration files, and cache extracted IMU/mocap/image streams locally under `data/` to avoid re-reading the 2.3 GB bag.
2. **Exploratory Data Analysis:** Verify sensor rates, timestamp sync/jitter, static gyro/accel biases, Allan deviation, image quality/keypoint stability, and mocap ground-truth trajectory stats.
3. **Frames & Camera Model:** Lock down frame conventions (world, IMU/body, `cam0`, `cam1`, mocap), gravity alignment, and equidistant/KB4 projection & undistortion.
4. **VIO Pipeline:**
   - Time-ordered data loading and IMU–frame synchronization
   - On-manifold IMU preintegration
   - Visual front-end (Shi-Tomasi/FAST detection, KLT optical flow, RANSAC outlier rejection)
   - Static or visual-inertial initialization
   - Sliding-window nonlinear optimization (or MSCKF) back-end
5. **Evaluation & Baselines:** Export TUM-format trajectories and compute ATE/RPE with `evo`, comparing against an established baseline (e.g., OpenVINS, Basalt, or VINS-Fusion).
