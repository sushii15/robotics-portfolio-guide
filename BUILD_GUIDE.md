# Robotics Portfolio — Detailed Build Guide
*Sasha Sam · December 2026 · Summer 2027 internship target*

> **How to use this guide.**  
> Each project has numbered milestones (ship these in order), a test table (every cell must be green before you call a milestone done), and a sources section (links to docs, datasets, and reference implementations). Work solo unless a collaborator actively volunteers. Record real numbers; never forward-project metrics you haven't measured.

---

## Project 1 — RobotTrace: Robot Regression & Incident Replay Platform

### What it is
A developer tool for an **indoor warehouse/delivery robot running in Gazebo simulation**.  
It records timestamped runs, compares candidates against a baseline, injects labeled faults, and surfaces the largest regressions through a machine-readable report and a CLI.  
An optional read-only diagnostic assistant (FastMCP) retrieves run metadata and points to evidence; pass/fail is always deterministic.

**Key employer signals:** ROS 2, Gazebo, C++/Python, rosbag2/MCAP, CI, structured evaluation, observability.

---

### Milestones

#### Milestone 1 — Reproducible simulation scaffold (Days 1–2)
**Goal:** A single command launches TurtleBot 3 in a standard indoor Gazebo world, runs a navigation task, and saves a bag and a run manifest.

| Step | Action |
|------|--------|
| 1.1 | Install ROS 2 Jazzy + Gazebo + Nav2 + TurtleBot 3 packages inside Docker. Confirm `ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py` completes without error. |
| 1.2 | Write a `run_scenario.py` Python script that sets a fixed random seed, publishes a Nav2 goal, waits for `NavigateToPose` action result, and writes a JSON manifest: `{scenario_id, seed, timestamp_start, timestamp_end, outcome, ros_distro, docker_image_digest}`. |
| 1.3 | Record a ROS 2 bag (MCAP format) of `/scan`, `/odom`, `/tf`, `/cmd_vel`, `/diagnostics` during the run. |
| 1.4 | Commit `Dockerfile`, `docker-compose.yml`, `run_scenario.py`, and an example manifest. Add a one-command `make demo` target. |

**Definition of done:** `make demo` on a clean checkout produces a bag and manifest in under 5 minutes. No hard-coded absolute paths.

---

#### Milestone 2 — Scenario suite and baseline (Days 3–5)
**Goal:** 10–20 distinct scenarios with multiple seeds. A baseline run is frozen and versioned.

| Step | Action |
|------|--------|
| 2.1 | Define 10 scenarios in YAML: each specifies goal pose, start pose, world variant, seed list (≥ 3 seeds each), and expected outcome (`SUCCESS`/`TIMEOUT`). |
| 2.2 | Write a `run_suite.py` orchestrator that launches Docker, runs every scenario/seed combination sequentially, and writes one manifest row per run to a SQLite database (`runs.db`). |
| 2.3 | Run the full suite once; tag that commit `baseline-v1`. Copy `runs.db` to `baselines/v1.db`. |
| 2.4 | Add `--dry-run` and `--scenario` filters to `run_suite.py` for fast iteration. |

**Definition of done:** `runs.db` contains ≥ 60 rows (10 scenarios × ≥ 3 seeds × baseline + 1 candidate run). `git show baseline-v1:baselines/v1.db` is readable by SQLite.

---

#### Milestone 3 — Metrics engine and regression report (Days 5–7)
**Goal:** A Python + C++ metrics pipeline compares candidate against baseline and writes a machine-readable diff report.

| Step | Action |
|------|--------|
| 3.1 | Write a Python `metrics.py` that reads bags and manifests and computes per-run: task success (bool), duration (s), peak RSS (MB), mean CPU %, dropped message count per topic, and topic publish frequency deviation. |
| 3.2 | Write a small C++ `bag_stats` binary (compiled in Docker) that uses the MCAP C++ reader to extract per-message latency statistics and emit JSON. Call it from `metrics.py`. |
| 3.3 | Write `compare.py` that loads baseline and candidate databases, computes per-scenario delta for each metric, flags regressions where delta exceeds a configurable threshold, and writes `report.json` and `report.md`. |
| 3.4 | Add a `--html` flag that generates a minimal self-contained HTML dashboard (no JS framework required). |

**Definition of done:** `python compare.py --baseline baselines/v1.db --candidate runs.db` produces `report.json` with keys `passed`, `regressions`, `improvements`, `run_count`. Regressions are sorted by severity.

---

#### Milestone 4 — Benign fault injection (Days 7–9)
**Goal:** 5+ labeled fault scenarios that test the platform's ability to detect and report known failure modes.

| Step | Action |
|------|--------|
| 4.1 | Implement the following benign simulation-only faults via ROS 2 node configuration or launch arguments: (a) `/scan` topic killed mid-run, (b) `/odom` artificially delayed 500 ms, (c) Nav2 planner CPU-throttled via `cpulimit`, (d) incorrect goal pose outside map bounds, (e) AMCL localization noise multiplied 5×. |
| 4.2 | Tag each fault type in the manifest with `fault_type` and `fault_injected_at_s`. |
| 4.3 | Add fault scenarios to `suite.yaml` alongside nominal scenarios. |
| 4.4 | Update `compare.py` to report diagnostic precision (faults flagged / faults injected) and recall (faults flagged / total regression flags). |

**Definition of done:** Running the fault suite produces ≥ 5 rows with `fault_type != null`. The report includes `diagnostic_precision` and `diagnostic_recall` with denominator stated.

---

#### Milestone 5 — Optional FastMCP diagnostic assistant (Days 9–10)
**Goal:** A read-only MCP tool that retrieves run metadata by run ID and surfaces the most relevant bag excerpt and report section. Pass/fail remains deterministic.

| Step | Action |
|------|--------|
| 5.1 | Expose two MCP tools: `get_run_summary(run_id)` → returns manifest row + metric row from SQLite; `get_regression_evidence(run_id, metric)` → returns the report section for that metric. |
| 5.2 | Add an `abstain` response when the run ID is not found or evidence is below a confidence threshold. |
| 5.3 | Write a system prompt that explicitly instructs the LLM to cite the evidence it used and to abstain rather than guess. |
| 5.4 | Log every query and response to `assistant_log.jsonl`. Annotate 20 queries with ground-truth fault labels. Measure: cite rate, abstain rate, correct-evidence rate. |

**Definition of done:** The assistant returns `abstain` on at least 3 of 5 queries about runs with no injected fault. It never makes a pass/fail determination; it surfaces evidence only.

---

#### Milestone 6 — CI and reproducibility gate (Day 10)
**Goal:** A deterministic test suite runs in GitHub Actions; one command re-creates the demo.

| Step | Action |
|------|--------|
| 6.1 | Add `pytest tests/` covering: schema validation of `report.json`, regression detection on a canned pair of SQLite databases, bag_stats binary returns valid JSON, fault manifest rows contain required fields. |
| 6.2 | Add a GitHub Actions workflow that builds the Docker image, runs `pytest`, and uploads `report.json` as an artifact. |
| 6.3 | Add `make reproduce-demo` that runs one scenario, generates a report, and prints a summary to stdout. |
| 6.4 | Record a 60–90 second screen capture showing: `make reproduce-demo`, the CLI report, and one before/after failure replay from a saved bag. |

**Definition of done:** CI is green on the default branch. `make reproduce-demo` exits 0 on a clean checkout in the Docker container. Demo video is committed to `docs/demo.mp4` or linked in README.

---

### Test Table — RobotTrace

| Test ID | What is tested | Pass condition | Fail action |
|---------|---------------|----------------|-------------|
| RT-T01 | `make demo` cold start | Completes in < 5 min, bag ≥ 1 MB, manifest valid JSON | Debug Docker layer or launch file |
| RT-T02 | Scenario suite completeness | ≥ 60 manifest rows, 0 null `outcome` fields | Re-run failed seeds; document timeouts |
| RT-T03 | Baseline reproducibility | Re-running baseline with same seeds produces duration within ± 10 % | Check non-deterministic Nav2 params; fix seed handling |
| RT-T04 | Regression detection | `compare.py` flags ≥ 1 regression when candidate has CPU-throttle fault | Inspect metric thresholds |
| RT-T05 | C++ bag_stats binary | Returns valid JSON with `latency_p50_ms`, `latency_p95_ms` per topic | Check MCAP reader linkage |
| RT-T06 | Fault manifest labeling | All fault runs have `fault_type` and `fault_injected_at_s` ≠ null | Fix `run_scenario.py` injection hooks |
| RT-T07 | Diagnostic precision/recall | Precision ≥ 0.70, Recall ≥ 0.60 on labeled fault set | Tune regression thresholds or add metrics |
| RT-T08 | MCP abstain rate | ≥ 3 of 5 no-fault queries return `abstain` | Tighten confidence threshold in system prompt |
| RT-T09 | pytest suite | All tests pass in CI | Fix schema or canned data |
| RT-T10 | HTML report renders | Opens in browser without JS errors, all metric rows visible | Fix template escaping |

---

### Honest limitations to document
- Replay reproduces recorded ROS topic inputs; it cannot recreate unrecorded physical events (e.g. real-world sensor noise distributions).
- CPU/RSS metrics depend on host machine; always record `uname -r`, Docker image digest, and CPU model in the manifest.
- The diagnostic assistant can be wrong; never use it to make automated real-world decisions.

---

### Sources — RobotTrace

| Resource | URL / Reference |
|----------|----------------|
| Nav2 Jazzy quickstart | https://docs.nav2.org/jazzy/getting_started/quickstart/quickstart/ |
| ROS 2 rosbag2 | https://github.com/ros2/rosbag2 |
| MCAP format and C++ reader | https://github.com/foxglove/mcap |
| TurtleBot 3 simulation | https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/ |
| Nav2 architecture | https://docs.nav2.org/concepts/index.html |
| ROS 2 action client (Python) | https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html |
| ROS 2 topic statistics | https://docs.ros.org/en/jazzy/Tutorials/Demos/Topic-Statistics-Demo.html |
| SQLite Python docs | https://docs.python.org/3/library/sqlite3.html |
| FastMCP | https://github.com/jlowin/fastmcp |
| GitHub Actions Docker build | https://docs.github.com/en/actions/publishing-packages/publishing-docker-images |
| cpulimit utility | https://github.com/opsengine/cpulimit |
| Foxglove for bag visualization | https://foxglove.dev/docs/studio |

---
---

## Project 2 — SenseBench: Multimodal Sensor and Firmware Validation Rig

### What it is
A **small low-voltage benchtop instrument** (RP2350/Pico 2 + IMU + distance or pressure sensor + USB webcam) with interrupt-driven C/C++ firmware, a binary telemetry protocol with sequence numbers, a Python host logger that aligns timestamps and reports drift, and an automated bench test harness that exercises fault recovery.

**Key employer signals:** Embedded C/C++, Pico SDK, interrupt-driven acquisition, timing/jitter measurement, sensor synchronization, host/device protocol, automated hardware tests, Python data pipeline.

---

### Hardware Bill of Materials

| Item | Example part | Notes |
|------|-------------|-------|
| MCU board | Raspberry Pi Pico 2 (RP2350) | Your existing board works |
| IMU | MPU-6050 or ICM-42688-P (I²C or SPI) | 6-DoF, cheap, well-documented |
| Distance sensor | VL53L0X (I²C ToF) or HC-SR04 | Use for alignment reference event |
| USB webcam | Any UVC-compliant webcam | Host-side only; no driver changes needed |
| Host computer | Linux laptop or desktop | Python 3.11+, pyserial, OpenCV |
| Oscilloscope / logic analyzer | Sigrok-compatible or Saleae | Optional but strongly recommended for timing claims |

All components operate at 3.3 V or 5 V. No high-voltage connections. Keep workspace clear.

---

### Milestones

#### Milestone 1 — Firmware acquisition core (Days 10–12)
**Goal:** Interrupt-driven IMU sampling at a fixed rate with DMA-buffered USB/UART output and timestamped frames.

| Step | Action |
|------|--------|
| 1.1 | Set up Pico SDK CMake project. Enable I²C (or SPI) for IMU, configure hardware timer interrupt at target rate (e.g. 100 Hz). Verify LED blinks at that rate before connecting sensor. |
| 1.2 | Read IMU in interrupt handler; push samples into a DMA-backed ring buffer to avoid blocking the interrupt. |
| 1.3 | Define binary frame format: `[0xAA][seq:u32][timestamp_us:u64][ax:i16][ay:i16][az:i16][gx:i16][gy:i16][gz:i16][crc8:u8]`. Document this in `protocol.md`. |
| 1.4 | Transmit frames over USB CDC at 921600 baud. Assert GPIO pin high at start of each frame transmission (alignment reference for oscilloscope). |
| 1.5 | Add a distance/pressure sensor on a second I²C address; interleave its frames with a different type byte `0xBB`. |

**Definition of done:** Host Python script receives and decodes ≥ 100 valid frames with no CRC errors over a 60-second run.

---

#### Milestone 2 — Host logger and time synchronization (Days 12–14)
**Goal:** Python logger that aligns device microsecond timestamps to host UTC, reports clock drift, and writes a synchronized CSV dataset.

| Step | Action |
|------|--------|
| 2.1 | Write `host_logger.py` using `pyserial`. Parse binary frames; validate CRC8; log to `session.csv`: `[host_time_ns, device_time_us, seq, ax, ay, az, gx, gy, gz, dist_mm]`. |
| 2.2 | Implement linear clock alignment: record `(host_time, device_time)` pairs at session start and every 60 s. Compute and log drift rate (ppm) and alignment uncertainty (± µs). |
| 2.3 | Detect and log missing sequence numbers as `{seq_expected, seq_received, gap_frames}` rows in `loss_log.csv`. |
| 2.4 | Generate four plots after each session: (a) sample interval distribution with median and p95, (b) host-to-device clock drift over time, (c) alignment error relative to LED reference event, (d) loss rate timeline. Save as `plots/session_<iso8601>.png`. |
| 2.5 | Write a 60-second reference dataset to `data/reference_run.csv` and commit it. |

**Definition of done:** `host_logger.py` runs for 10 minutes without crash. Plots are generated. `loss_log.csv` exists (may be empty on clean run).

---

#### Milestone 3 — Automated bench test harness (Days 14–16)
**Goal:** A Python test harness that injects five fault conditions and verifies detection and recovery, all within the hobby bench.

| Step | Action |
|------|--------|
| 3.1 | **Fault A — missing frames:** Kill the serial port mid-session by toggling host-side `serial.close()`; verify `loss_log.csv` captures the gap. |
| 3.2 | **Fault B — USB unplug/reconnect:** Physically unplug and replug USB; verify logger reconnects in < 10 s and sequence numbers resume monotonically. |
| 3.3 | **Fault C — constant sensor reading:** Cover IMU with hand to simulate a stuck reading; detect runs of ≥ 20 identical accelerometer samples and flag in `anomaly_log.csv`. |
| 3.4 | **Fault D — timing change:** Modify firmware to double the interrupt interval at runtime via UART command; verify host reports frequency deviation > 20 %. |
| 3.5 | **Fault E — clock wrap:** Inject artificial 32-bit timestamp rollover in firmware (test mode); verify host alignment code handles it without producing negative deltas. |
| 3.6 | Write `pytest tests/bench/` that replays captured session CSVs from each fault and asserts detection outcomes. |

**Definition of done:** All five faults are exercised and their detection outcomes documented in `bench_results.md`. `pytest tests/bench/` passes with no hardware connected.

---

#### Milestone 4 — Comparative acquisition experiment (Days 16–17)
**Goal:** Measure and compare polling vs. interrupt-driven acquisition under identical conditions. Report actual numbers.

| Step | Action |
|------|--------|
| 4.1 | Implement a `--polling` firmware mode that reads IMU in a tight loop instead of using the hardware interrupt. |
| 4.2 | Run both modes for 10 minutes each at the same target rate. Record: median sample interval, p95 jitter, missed-sample count, MCU idle-loop count (via cycle counter). |
| 4.3 | Tabulate results in `experiments/polling_vs_interrupt.md` with instrument limits noted. |
| 4.4 | Add one optional specialty: either (a) a tiny 3-class gesture classifier on-device using CMSIS-NN with measured RAM/flash/latency, or (b) a versioned firmware OTA-update exercise over USB with rollback test. |

**Definition of done:** Table exists with both conditions measured. Conclusion states which is better and why, with numbers.

---

#### Milestone 5 — Documentation and reproducibility package (Day 17)
**Goal:** Anyone with the same hardware can reproduce the experiment.

| Step | Action |
|------|--------|
| 5.1 | Annotated block diagram (`docs/block_diagram.svg`) showing MCU, sensors, host, and signal paths. |
| 5.2 | BOM with part numbers, supplier links, and approximate cost. |
| 5.3 | Wiring photo committed to `docs/wiring.jpg`. |
| 5.4 | `QUICKSTART.md`: flash firmware, install Python deps, run logger, run tests. |
| 5.5 | `LIMITATIONS.md`: bench-only scope; oscilloscope measurements are advisory where instrument was not available; timing claims apply to this specific MCU and clock configuration. |
| 5.6 | 60-second live demo video committed to `docs/demo.mp4` or linked. |

**Definition of done:** A lab peer (or you after 2 weeks) can reproduce a 60-second run from QUICKSTART.md without asking clarifying questions.

---

### Test Table — SenseBench

| Test ID | What is tested | Pass condition | Fail action |
|---------|---------------|----------------|-------------|
| SB-T01 | CRC8 frame integrity | Zero CRC errors in 10-minute nominal run | Check baud rate, buffer size, or USB CDC flow control |
| SB-T02 | Sample interval p95 jitter | p95 < 2× median interval | Check interrupt latency; disable conflicting ISRs |
| SB-T03 | Clock drift measurement | Drift rate reported in ppm; alignment uncertainty < 500 µs | Increase calibration point frequency |
| SB-T04 | Fault A — gap detection | `loss_log.csv` records gap within 1 s of serial close | Fix sequence-number gap detection logic |
| SB-T05 | Fault B — USB reconnect | Logger reconnects and resumes in < 10 s | Add retry loop to `host_logger.py` open() |
| SB-T06 | Fault C — stuck reading | `anomaly_log.csv` flags constant-value run within 5 s | Tune window size or threshold |
| SB-T07 | Fault D — frequency change | Host reports deviation > 20 % from target rate | Check frequency estimator window |
| SB-T08 | Fault E — timestamp rollover | No negative time-deltas after rollover | Fix alignment arithmetic for 32-bit wrap |
| SB-T09 | Polling vs interrupt table | Both rows populated; conclusions cite measured numbers | Re-run if conditions differed |
| SB-T10 | pytest bench suite | All replay tests pass without hardware | Fix CSV replay fixtures |
| SB-T11 | QUICKSTART reproducibility | Peer completes run without undocumented steps | Update QUICKSTART until this passes |

---

### Honest limitations to document
- Timing claims apply to this MCU at this clock frequency; different silicon or temperature may differ.
- USB CDC introduces variable host-side latency; for sub-millisecond alignment, use a hardware UART with hardware timestamps.
- Oscilloscope measurements are advisory; if no scope was available, state that explicitly.
- On-device inference latency measured here is not transferable to other MCU models.

---

### Sources — SenseBench

| Resource | URL / Reference |
|----------|----------------|
| Pico SDK hardware APIs | https://www.raspberrypi.com/documentation/pico-sdk/hardware.html |
| RP2350 datasheet | https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf |
| Pico SDK DMA docs | https://www.raspberrypi.com/documentation/pico-sdk/hardware.html#hardware_dma |
| Pico SDK PIO docs | https://www.raspberrypi.com/documentation/pico-sdk/hardware.html#hardware_pio |
| MPU-6050 register map | https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf |
| ICM-42688-P datasheet | https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/ds-000347-icm-42688-p-v1.6.pdf |
| VL53L0X API and porting guide | https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html |
| CRC8 algorithms in C | https://www.nongnu.org/avr-libc/user-manual/group__util__crc.html |
| pyserial docs | https://pyserial.readthedocs.io/en/latest/ |
| Sigrok (logic analyzer software) | https://sigrok.org/wiki/Main_Page |
| CMSIS-NN for MCU inference | https://github.com/ARM-software/CMSIS-NN |
| USB CDC on Pico (TinyUSB) | https://github.com/hathach/tinyusb/tree/master/examples/device/cdc_uart |
| Pico SDK examples | https://github.com/raspberrypi/pico-examples |
| pytest documentation | https://docs.pytest.org/en/stable/ |

---
---

## Project 3 — GripBench: Learning-Based Robotic Assembly & Inspection

### What it is
A tabletop pick-and-place and inspection benchmark for safe objects (foam blocks, mock parts, LEGO).  
A classical-vision scripted baseline is compared against a learned imitation policy (ACT via LeRobot).  
Evaluation covers held-out positions, lighting changes, clutter, and occlusion.  
An error taxonomy and one documented improvement cycle are required deliverables.  
Begin in simulation; use a real SO-101 arm only if lab access is available and confirmed.

**Key employer signals:** PyTorch, OpenCV, LeRobot/ACT, synchronized datasets, evaluation under distribution shift, error taxonomy, manipulation + inspection.

---

### Milestones

#### Milestone 1 — Simulation environment and task definition (Days 17–19)
**Goal:** A working simulated pick-and-place task with a scripted oracle policy, reproducible from one command.

| Step | Action |
|------|--------|
| 1.1 | Select a LeRobot-supported simulation benchmark (e.g. `lerobot/gym_pusht`, `lerobot/aloha_sim_insertion_human`). Alternatively, set up a MuJoCo or PyBullet tabletop scene with a 6-DoF arm, a camera, and two object classes (e.g. red block → tray A, blue block → tray B). Document the choice and why. |
| 1.2 | Define one narrowly scoped task: "pick block matching color cue from start zone, place in correct tray." Define success: block lands in correct tray ± 15 mm and stays for 2 s. |
| 1.3 | Write a scripted oracle policy using ground-truth simulator state (not camera). Measure oracle success rate over 50 trials — this is your ceiling. |
| 1.4 | Record 50 oracle demonstrations, synchronized: RGB frame (30 fps), joint positions, joint velocities, end-effector pose, action. Use LeRobot `LeRobotDataset` format or `HDF5` with a dataset card. Document train/test split (40/10). |
| 1.5 | Commit `environment.md` with simulator version, random seed range, and camera intrinsics. |

**Definition of done:** Oracle success ≥ 90 % over 50 trials. Dataset committed with dataset card. `python scripts/collect_demos.py --n 50` runs without error.

---

#### Milestone 2 — Classical-vision scripted baseline (Days 19–20)
**Goal:** A vision-only baseline that uses color/contour detection (no learning) to pick and place. Establishes a floor.

| Step | Action |
|------|--------|
| 2.1 | Implement `classical_policy.py`: detect block centroid using HSV color mask + `cv2.findContours`, compute pick pose via camera-to-world calibration homography, execute open-loop pick-and-place motion. |
| 2.2 | Evaluate on 50 held-out trials (same seed range, never used in demo collection). Record per-trial: success (bool), completion time (s), failure category (detection failure / pose error / grasp failure / placement failure). |
| 2.3 | Tabulate: success rate, mean time, failure distribution. |
| 2.4 | Visualize 5 failure frames with annotated bounding boxes. |

**Definition of done:** Baseline evaluation complete; results committed to `results/classical_baseline.json`. Failure taxonomy has ≥ 2 non-empty categories.

---

#### Milestone 3 — ACT imitation learning policy (Days 20–24)
**Goal:** A trained ACT policy evaluated against the same held-out set as the baseline, with a fair comparison.

| Step | Action |
|------|--------|
| 3.1 | Follow the LeRobot ACT training tutorial. Train on the 40 training demonstrations. Log: epoch, train loss, validation loss, wall-clock time, GPU model and VRAM. |
| 3.2 | Evaluate the trained policy on the same 50 held-out trials used for the baseline. Use identical evaluation code — do not change the success criterion. |
| 3.3 | Record per-trial: success, completion time, failure category. Compute: success rate, mean time, 95 % binomial confidence interval on success rate. |
| 3.4 | Implement a **bounded uncertainty reject**: if the policy's predicted action variance exceeds a threshold, output `ABSTAIN` instead of an action, log the frame, and skip the trial. Count abstentions separately; do not include them in success rate. |
| 3.5 | Compare baseline and ACT side-by-side in `results/comparison_table.md`. State hardware, model checkpoint hash, and training split for reproducibility. |

**Definition of done:** ACT evaluation completed on the same 50-trial set. Comparison table exists. Confidence intervals are computed and stated.

---

#### Milestone 4 — Distribution shift evaluation (Days 24–26)
**Goal:** Evaluate both policies under three held-out scene conditions the model was not trained on.

| Step | Action |
|------|--------|
| 4.1 | **Condition A — position shift:** Start zone offset by 10 cm. Evaluate 20 trials each policy. |
| 4.2 | **Condition B — lighting change:** Reduce ambient light by 50 % (or add simulated point shadow). Evaluate 20 trials. |
| 4.3 | **Condition C — clutter:** Add 2 distractor objects of similar color. Evaluate 20 trials. |
| 4.4 | Do **not** change the evaluation protocol or success criterion after seeing results. Record the protocol in `experiments/eval_protocol.md` before running. |
| 4.5 | Tabulate: success rate per condition per policy with sample size. Note which condition degraded each policy most. |

**Definition of done:** 3 conditions × 2 policies × 20 trials = 120 additional trials logged. `results/distribution_shift.json` committed.

---

#### Milestone 5 — Error taxonomy and one improvement cycle (Days 26–28)
**Goal:** Identify the dominant failure mode; implement and measure one targeted fix.

| Step | Action |
|------|--------|
| 5.1 | Aggregate failure categories across all ACT trials. Build error taxonomy: `{detection_failure, incorrect_pose, grasp_failure, placement_failure, calibration_mismatch, abstain}`. Count each. |
| 5.2 | Identify the single largest failure category. Implement one fix: e.g. if detection failures dominate, add HSV pre-processing before the policy's camera input; if pose errors dominate, refine camera calibration. |
| 5.3 | Re-evaluate the fixed policy on the same 50-trial nominal held-out set. Report delta in success rate with confidence intervals. If the fix made no difference, say so and explain why. |
| 5.4 | Build a **model card** (`MODEL_CARD.md`): task, training data, evaluation conditions, limitations, failure taxonomy, hardware. |
| 5.5 | Build a **dataset card** (`DATASET_CARD.md`): collection procedure, labeling criteria, train/val/test split, known biases, storage format. |

**Definition of done:** Error taxonomy has counts. Post-fix re-evaluation is documented. Model card and dataset card are committed.

---

#### Milestone 6 — Reproducibility package and demo (Day 28)
**Goal:** Experiment is reproducible from a single script. Demo video shows successes and failures.

| Step | Action |
|------|--------|
| 6.1 | Write `reproduce_experiment.sh` that installs deps, downloads dataset, trains ACT for 5 epochs (fast validation), and runs 10 nominal trials, writing `quick_results.json`. |
| 6.2 | Commit training manifest: `{model_checkpoint_hash, dataset_hash, training_config, eval_seed_range}`. |
| 6.3 | Record 60–90 second demo video: 2 successes, 2 failures (with failure category labeled on screen), 1 abstain event. Commit to `docs/demo.mp4` or link. |
| 6.4 | Generate a 1-page result chart: success rate bar chart (oracle / classical / ACT / ACT-fixed) with error bars. |

**Definition of done:** `reproduce_experiment.sh` exits 0 on a clean checkout. Result chart is committed. Demo video exists.

---

### Test Table — GripBench

| Test ID | What is tested | Pass condition | Fail action |
|---------|---------------|----------------|-------------|
| GB-T01 | Oracle success ceiling | ≥ 90 % over 50 trials | Debug simulator or scripted policy |
| GB-T02 | Dataset completeness | 50 demos, all with RGB + joint + action frames, no null rows | Fix collection script sync |
| GB-T03 | Train/test isolation | No train-set seeds appear in held-out eval | Audit split manifest |
| GB-T04 | Classical baseline categories | ≥ 2 non-empty failure categories in results JSON | Collect more failure trial logs |
| GB-T05 | ACT evaluation parity | ACT and classical evaluated on identical 50-trial set, same success criterion | Re-run with locked eval script |
| GB-T06 | Confidence intervals | Success rates have 95 % binomial CI reported | Add `scipy.stats.proportion_confint` |
| GB-T07 | Abstain logic | ABSTAIN triggered on ≥ 1 high-variance trial; abstentions excluded from success rate | Tune variance threshold |
| GB-T08 | Distribution shift not leaked | Eval protocol committed before shift experiments run | Check git log timestamps |
| GB-T09 | Error taxonomy completeness | All failure trials categorized; counts sum to total failures | Re-audit uncategorized trials |
| GB-T10 | Post-fix re-evaluation | Re-eval run on same nominal 50-trial set; delta reported with CI | Re-run if held-out set changed |
| GB-T11 | Reproducibility script | `reproduce_experiment.sh` exits 0 on clean checkout | Fix dependency or path issues |
| GB-T12 | Model + dataset cards | Both files exist, non-empty, include limitations section | Write missing sections |

---

### Honest limitations to document
- ~50 demonstrations is a starting target; it may not be sufficient for robust generalization — state the actual training count and test results honestly.
- Simulation-to-real gap: sim results do not transfer to a physical arm without further calibration; label sim and physical results separately if both are run.
- Confidence intervals are approximate (binomial); for small sample sizes, report exact intervals.
- The improvement cycle tests one fix on the nominal set; it does not prove general improvement.

---

### Sources — GripBench

| Resource | URL / Reference |
|----------|----------------|
| LeRobot imitation-learning tutorial | https://huggingface.co/docs/lerobot/il_robots |
| LeRobot ACT policy | https://huggingface.co/docs/lerobot/act |
| LeRobot supported simulation benchmarks | https://huggingface.co/docs/lerobot/index |
| SO-101 arm hardware guide | https://huggingface.co/docs/lerobot/so101 |
| ACT paper (Zhao et al., 2023) | https://arxiv.org/abs/2304.13705 |
| OpenCV color detection tutorial | https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html |
| OpenCV camera calibration | https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html |
| PyTorch training loop docs | https://pytorch.org/tutorials/beginner/introyt/trainingyt.html |
| HuggingFace datasets format | https://huggingface.co/docs/datasets/en/index |
| Binomial confidence intervals (scipy) | https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.proportion_confint.html |
| MuJoCo Python bindings | https://mujoco.readthedocs.io/en/stable/python.html |
| PyBullet quickstart | https://docs.google.com/document/d/10sXEhzFRSnvFcl3XxNGhnD4N2SedqwdAvK3dsihxVUA |
| LeRobot gym_pusht environment | https://github.com/huggingface/gym-pusht |
| MLflow experiment tracking | https://mlflow.org/docs/latest/tracking.html |
| Model card guidance (HuggingFace) | https://huggingface.co/docs/hub/model-cards |
| Dataset card guidance (HuggingFace) | https://huggingface.co/docs/hub/datasets-cards |

---
---

## 4-Week Execution Schedule

| Days | Project | Milestone | Evidence committed |
|------|---------|-----------|-------------------|
| 1–2 | RobotTrace | M1 — Sim scaffold | Bag + manifest in repo |
| 3–5 | RobotTrace | M2 — Scenario suite + baseline | `baselines/v1.db`, `baseline-v1` tag |
| 5–7 | RobotTrace | M3 — Metrics engine + report | `report.json`, `report.md` |
| 7–9 | RobotTrace | M4 — Fault injection | Fault rows in DB, precision/recall |
| 9–10 | RobotTrace | M5–M6 — MCP assistant + CI | CI green, demo video |
| 10–12 | SenseBench | M1 — Firmware core | CRC-valid frames at target rate |
| 12–14 | SenseBench | M2 — Host logger + sync | `reference_run.csv`, drift plots |
| 14–16 | SenseBench | M3 — Fault harness | `bench_results.md`, pytest green |
| 16–17 | SenseBench | M4–M5 — Comparison + docs | `polling_vs_interrupt.md`, QUICKSTART |
| 17–19 | GripBench | M1 — Sim env + task | Dataset card, oracle ≥ 90 % |
| 19–20 | GripBench | M2 — Classical baseline | `classical_baseline.json` |
| 20–24 | GripBench | M3 — ACT policy | `comparison_table.md`, CI |
| 24–26 | GripBench | M4 — Distribution shift | `distribution_shift.json` |
| 26–28 | GripBench | M5–M6 — Taxonomy + repro | Model/dataset cards, demo video |

**If only 1 week is available:** Complete RobotTrace M1–M4 only. A single credible regression report beats three half-finished repos.

**If hardware is not yet accessible:** Skip SenseBench M1–M4 until lab access; advance GripBench to Day 10.

---

## Cross-Project Notes

### Leadership evidence per project
For each project: write a one-page design review (problem, options considered, decision, test criteria, what you learned) before starting implementation. Track issues in GitHub Issues. If a peer reviews code, record it. If you work alone, say so. Do not invent collaborators.

### What interviewers will ask — prepare three answers per project
1. One design decision you made and why (e.g. "I used interrupt-driven acquisition instead of polling because polling introduced 2× jitter at 100 Hz — I measured it.")
2. One failure you investigated (cite the specific evidence you used to diagnose it).
3. One limitation you documented honestly (e.g. "Replay cannot recreate unrecorded physical noise distributions").

### What NOT to claim until tested
- Never list ROS 2, Gazebo, ACT, or Pico SDK as skills until the corresponding milestones are complete.
- Never quote a metric from a local run as a résumé bullet until it is committed and reproducible.
- Label simulation results and physical results separately at all times.
