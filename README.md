# sar-drone

Open-source drone for search and rescue where GPS does not work (inside buildings, under collapsed structures, in tunnels).
The drone finds its own position with a camera and motion sensor (visual-inertial SLAM) and detects and tracks victims lying on the ground, running on a Jetson Orin Nano.

Team **Wandering Pegasus**, National Yang Ming Chiao Tung University (NYCU), 11th TSMC Youth Dream Program.

## What is here today (12 Dec 2026)

| Folder | What is in it now | Owner |
|---|---|---|
| `results_perception/` | Pretrained YOLO11-pose (n / s / m) on three of our own phone videos: detection rate, latency, GPU memory, example frames (faces pixelated), scripts to rerun | Jay |
| `localization/` | ORB-SLAM3 (stereo-inertial) on the public EuRoC dataset: trajectory error, drift, per-frame time, scripts to install, download and rerun | Kevin |
| `hardware/` | README only so far | Capybara (水豚) |
| `evaluation/` | README only so far | Judy |
| `docs/` | README only so far | Thu Hang |

Not uploaded yet: the 30 cm drone CAD, the door-station software and the wiring table.
Planned releases: v0.1 (03/2027, first drone built), v0.2 (06/2027, dataset v1 and victim pinning), v1.0 (09/2027, full mission and handbook).

Each folder has its own README saying how to rerun its results.
Do not commit videos or large files; share them by link.

## License

Each part of the repo is under the license that fits it:

| Part | License | Covers | Full text |
|---|---|---|---|
| Source code | **AGPL-3.0-only** | Every script and program: `*.py`, `*.sh` | [`LICENSE`](LICENSE) |
| Hardware design | **CERN-OHL-S-2.0** | CAD (STEP, DXF, STL), wiring tables, drawings in `hardware/` | [`LICENSES/CERN-OHL-S-2.0.txt`](LICENSES/CERN-OHL-S-2.0.txt) |
| Documents and data | **CC BY 4.0** | READMEs, write-ups, figures, labels, result tables, logs, trajectories | [`LICENSES/CC-BY-4.0.txt`](LICENSES/CC-BY-4.0.txt) |
| Images of people | **CC BY-NC 4.0** | `results_perception/examples/` and any later image or video frame that shows a person | [`LICENSES/CC-BY-NC-4.0.txt`](LICENSES/CC-BY-NC-4.0.txt) |

Copyright © 2026 the Wandering Pegasus team and contributors.

**What AGPL-3.0 means here.** You may use, change, sell and run this code as a service.
If you give a changed version to others, including over a network, you must publish the source of that version under the same license.
We chose AGPL-3.0 because the person detector is Ultralytics YOLO11, which is itself AGPL-3.0 ([ultralytics.com/license](https://www.ultralytics.com/license)).
A company that wants a closed product from the victim-detection part must buy an Ultralytics Enterprise License or replace the detector.

**Why CC BY-NC for images of people.** To protect the people shown. These images may be used for research and teaching, with credit, but not commercially.

### Third-party files (not covered by the table above)

They keep their own licenses:

| File | Source | License |
|---|---|---|
| `localization/gt/V1_01_easy_openvins_corrected.tum` | Corrected EuRoC ground truth, copied from [OpenVINS](https://github.com/rpng/open_vins) `ov_data/euroc_mav/V1_01_easy.txt` (commit `69488123`) | GPL-3.0 (OpenVINS) |
| `localization/configs/EuRoC_noLC.yaml` | [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) `Examples/Stereo-Inertial/EuRoC.yaml` with one line changed (`loopClosing: 0`) | GPL-3.0 (ORB-SLAM3) |

Not stored in this repo; the scripts download or install them:
- the EuRoC MAV dataset (ETH Zürich ASL): `localization/scripts/download_euroc.sh`;
- YOLO11 weights (Ultralytics): downloaded automatically on first run;
- ORB-SLAM3 itself: `localization/scripts/setup_orbslam3*.sh`.

The Round 2 test on the public CAUCAFall dataset is not in this repo yet.
When it is added, the dataset will be linked, not copied.

Results computed from EuRoC should also cite the EuRoC paper (Burri et al., IJRR 2016).

## What we keep out of the repo

1. **Raw videos, photos with visible faces, and voice recordings.**
   Only frames with faces blurred or pixelated go online.
   In Taiwan, an image that identifies a person is personal data.
2. **Names of people we interview,** unless they agree in writing.
3. **Keys, certificates and Wi-Fi passwords.**
   These are generated on each machine and never committed.
4. **Detailed interior maps of real test buildings,** unless the building manager agrees.
   Otherwise, building and room names are removed.
5. **Numbers we have not measured.**
   Estimates are labelled "estimate" next to the number.

**People shown in an image** can ask for it to be removed by opening an issue.
We remove it from the next release.
Copies that someone has already downloaded cannot be recalled.

## Responsible use

The detector finds *a person* (class `person` and body keypoints).
It does not recognise *who* the person is: there is no face recognition, and we will not add it.
This project is meant for search and rescue.

## Contact

Open an issue on this repository.
