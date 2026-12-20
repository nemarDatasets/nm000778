# Both Knees fNIRS MI dataset

## Overview

BIDS-NIRS (BIDS 1.10.0, raw SNIRF 1.1) dataset from exactly 12 subjects, with no sessions, and exactly 12 continuous-wave fNIRS recordings for task-motorimagery. Each recording has exactly 40 channels and a sampling rate of exactly 10.1725 Hz. The source deposit is Figshare 10.6084/m9.figshare.29979529.v1 (Version 1), licensed CC-BY-4.0.

The recordings were acquired with a NIRx NIRSport2 using 8 sources, 8 detectors, 20 source-detector pairs, and wavelengths 760 nm and 850 nm. Measurement dates in the SNIRF files are coarsened to January 1 of the recording year. The repository also contains the fNIRS montage derivative and a four-file NeuralReport quality-control summary under `derivatives/neuralreport/`.

## Recording inventory

There are exactly 12 subjects, no sessions, and exactly 12 recordings:

| Subject | Recording | Channels | Sampling rate (Hz) |
| --- | --- | ---: | ---: |
| sub-01 | sub-01/nirs/sub-01_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-03 | sub-03/nirs/sub-03_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-07 | sub-07/nirs/sub-07_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-08 | sub-08/nirs/sub-08_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-10 | sub-10/nirs/sub-10_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-11 | sub-11/nirs/sub-11_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-15 | sub-15/nirs/sub-15_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-16 | sub-16/nirs/sub-16_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-17 | sub-17/nirs/sub-17_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-18 | sub-18/nirs/sub-18_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-19 | sub-19/nirs/sub-19_task-motorimagery_nirs.snirf | 40 | 10.1725 |
| sub-21 | sub-21/nirs/sub-21_task-motorimagery_nirs.snirf | 40 | 10.1725 |

All recordings use task `motorimagery`; their channel tables are the corresponding `*_task-motorimagery_channels.tsv` files and each contains 40 channel rows.

## Upstream citation

Please cite the original upstream dataset: Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman (2025), “Both Knees fNIRS MI dataset”, Figshare, Version 1, https://doi.org/10.6084/m9.figshare.29979529.v1.

The associated publication is Khan, H., Minhas, H. S., Naseer, N., Nazeer, H., & Mirtaheri, P. (2025), *Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks*, *Frontiers in Robotics and AI*, https://doi.org/10.3389/frobt.2025.1695169.

## Licence and ethics

The repository license is CC-BY-4.0, matching `dataset_description.json` and the official text in `LICENSE`.

Ethical approvals recorded in `dataset_description.json` were granted by the Ethical Committee at Air University under Approval No. AU/EA/2021/03/003 and AU/EA/2023/02/008.

## Directory layout

The following inventory is generated from every real file and directory in this worktree (excluding the Git administrative directory); every listed path exists on disk.

```text
.bidsignore
.gitattributes
.github
.github/workflows
.github/workflows/bids-validation.yml
.github/workflows/pr-merge.yml
.github/workflows/version-check.yml
.gitignore
.nemar
.nemar/metadata.json
CHANGES
LICENSE
README.md
code
code/README
code/conversion
code/conversion/inputs
code/conversion/inputs/plan_row.json
code/conversion/reproduce.py
code/conversion/requirements.txt
code/conversion/run.sh
code/conversion/scripts
code/conversion/scripts/fnirs_bids
code/conversion/scripts/fnirs_bids/__init__.py
code/conversion/scripts/fnirs_bids/bids_writer.py
code/conversion/scripts/fnirs_bids/configs
code/conversion/scripts/fnirs_bids/configs/figshare_29979529.json
code/conversion/scripts/fnirs_bids/convert.py
code/conversion/scripts/fnirs_bids/dataset_text.py
code/conversion/scripts/fnirs_bids/gate.py
code/conversion/scripts/fnirs_bids/model.py
code/conversion/scripts/fnirs_bids/packet.py
code/conversion/scripts/fnirs_bids/privacy.py
code/conversion/scripts/fnirs_bids/readers.py
code/conversion/scripts/fnirs_bids/readers_table.py
code/conversion/scripts/fnirs_bids/readers_vendor.py
code/conversion/scripts/fnirs_bids/snirf_io.py
code/conversion/scripts/fnirs_bids/stage.py
code/processing
code/processing/README
code/processing/config.py
code/processing/fnirs_pipeline.py
code/qc
code/qc/README
code/qc/channels.json
code/qc/recordings.tsv
code/qc/units.json
code/summary.json
dataset_description.json
derivatives
derivatives/fnirs-montage
derivatives/fnirs-montage/README.md
derivatives/fnirs-montage/dataset_description.json
derivatives/fnirs-montage/montage_recordings.tsv
derivatives/fnirs-montage/montages
derivatives/fnirs-montage/montages.tsv
derivatives/fnirs-montage/montages/channels.json
derivatives/fnirs-montage/montages/m2d0a9302da7393b9_channels.tsv
derivatives/fnirs-montage/montages/m2d0a9302da7393b9_optodes.tsv
derivatives/fnirs-montage/sub-01
derivatives/fnirs-montage/sub-01/nirs
derivatives/fnirs-montage/sub-01/nirs/sub-01_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-01/nirs/sub-01_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-03
derivatives/fnirs-montage/sub-03/nirs
derivatives/fnirs-montage/sub-03/nirs/sub-03_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-03/nirs/sub-03_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-07
derivatives/fnirs-montage/sub-07/nirs
derivatives/fnirs-montage/sub-07/nirs/sub-07_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-07/nirs/sub-07_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-08
derivatives/fnirs-montage/sub-08/nirs
derivatives/fnirs-montage/sub-08/nirs/sub-08_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-08/nirs/sub-08_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-10
derivatives/fnirs-montage/sub-10/nirs
derivatives/fnirs-montage/sub-10/nirs/sub-10_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-10/nirs/sub-10_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-11
derivatives/fnirs-montage/sub-11/nirs
derivatives/fnirs-montage/sub-11/nirs/sub-11_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-11/nirs/sub-11_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-15
derivatives/fnirs-montage/sub-15/nirs
derivatives/fnirs-montage/sub-15/nirs/sub-15_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-15/nirs/sub-15_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-16
derivatives/fnirs-montage/sub-16/nirs
derivatives/fnirs-montage/sub-16/nirs/sub-16_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-16/nirs/sub-16_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-17
derivatives/fnirs-montage/sub-17/nirs
derivatives/fnirs-montage/sub-17/nirs/sub-17_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-17/nirs/sub-17_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-18
derivatives/fnirs-montage/sub-18/nirs
derivatives/fnirs-montage/sub-18/nirs/sub-18_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-18/nirs/sub-18_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-19
derivatives/fnirs-montage/sub-19/nirs
derivatives/fnirs-montage/sub-19/nirs/sub-19_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-19/nirs/sub-19_space-fsaverage_optodes.tsv
derivatives/fnirs-montage/sub-21
derivatives/fnirs-montage/sub-21/nirs
derivatives/fnirs-montage/sub-21/nirs/sub-21_space-fsaverage_coordsystem.json
derivatives/fnirs-montage/sub-21/nirs/sub-21_space-fsaverage_optodes.tsv
derivatives/neuralreport
derivatives/neuralreport/README.md
derivatives/neuralreport/dataset_description.json
derivatives/neuralreport/report.html
derivatives/neuralreport/summary.json
participants.json
participants.tsv
sub-01
sub-01/nirs
sub-01/nirs/sub-01_coordsystem.json
sub-01/nirs/sub-01_optodes.tsv
sub-01/nirs/sub-01_task-motorimagery_channels.tsv
sub-01/nirs/sub-01_task-motorimagery_events.tsv
sub-01/nirs/sub-01_task-motorimagery_nirs.json
sub-01/nirs/sub-01_task-motorimagery_nirs.snirf
sub-03
sub-03/nirs
sub-03/nirs/sub-03_coordsystem.json
sub-03/nirs/sub-03_optodes.tsv
sub-03/nirs/sub-03_task-motorimagery_channels.tsv
sub-03/nirs/sub-03_task-motorimagery_events.tsv
sub-03/nirs/sub-03_task-motorimagery_nirs.json
sub-03/nirs/sub-03_task-motorimagery_nirs.snirf
sub-07
sub-07/nirs
sub-07/nirs/sub-07_coordsystem.json
sub-07/nirs/sub-07_optodes.tsv
sub-07/nirs/sub-07_task-motorimagery_channels.tsv
sub-07/nirs/sub-07_task-motorimagery_events.tsv
sub-07/nirs/sub-07_task-motorimagery_nirs.json
sub-07/nirs/sub-07_task-motorimagery_nirs.snirf
sub-08
sub-08/nirs
sub-08/nirs/sub-08_coordsystem.json
sub-08/nirs/sub-08_optodes.tsv
sub-08/nirs/sub-08_task-motorimagery_channels.tsv
sub-08/nirs/sub-08_task-motorimagery_events.tsv
sub-08/nirs/sub-08_task-motorimagery_nirs.json
sub-08/nirs/sub-08_task-motorimagery_nirs.snirf
sub-10
sub-10/nirs
sub-10/nirs/sub-10_coordsystem.json
sub-10/nirs/sub-10_optodes.tsv
sub-10/nirs/sub-10_task-motorimagery_channels.tsv
sub-10/nirs/sub-10_task-motorimagery_events.tsv
sub-10/nirs/sub-10_task-motorimagery_nirs.json
sub-10/nirs/sub-10_task-motorimagery_nirs.snirf
sub-11
sub-11/nirs
sub-11/nirs/sub-11_coordsystem.json
sub-11/nirs/sub-11_optodes.tsv
sub-11/nirs/sub-11_task-motorimagery_channels.tsv
sub-11/nirs/sub-11_task-motorimagery_events.tsv
sub-11/nirs/sub-11_task-motorimagery_nirs.json
sub-11/nirs/sub-11_task-motorimagery_nirs.snirf
sub-15
sub-15/nirs
sub-15/nirs/sub-15_coordsystem.json
sub-15/nirs/sub-15_optodes.tsv
sub-15/nirs/sub-15_task-motorimagery_channels.tsv
sub-15/nirs/sub-15_task-motorimagery_events.tsv
sub-15/nirs/sub-15_task-motorimagery_nirs.json
sub-15/nirs/sub-15_task-motorimagery_nirs.snirf
sub-16
sub-16/nirs
sub-16/nirs/sub-16_coordsystem.json
sub-16/nirs/sub-16_optodes.tsv
sub-16/nirs/sub-16_task-motorimagery_channels.tsv
sub-16/nirs/sub-16_task-motorimagery_events.tsv
sub-16/nirs/sub-16_task-motorimagery_nirs.json
sub-16/nirs/sub-16_task-motorimagery_nirs.snirf
sub-17
sub-17/nirs
sub-17/nirs/sub-17_coordsystem.json
sub-17/nirs/sub-17_optodes.tsv
sub-17/nirs/sub-17_task-motorimagery_channels.tsv
sub-17/nirs/sub-17_task-motorimagery_events.tsv
sub-17/nirs/sub-17_task-motorimagery_nirs.json
sub-17/nirs/sub-17_task-motorimagery_nirs.snirf
sub-18
sub-18/nirs
sub-18/nirs/sub-18_coordsystem.json
sub-18/nirs/sub-18_optodes.tsv
sub-18/nirs/sub-18_task-motorimagery_channels.tsv
sub-18/nirs/sub-18_task-motorimagery_events.tsv
sub-18/nirs/sub-18_task-motorimagery_nirs.json
sub-18/nirs/sub-18_task-motorimagery_nirs.snirf
sub-19
sub-19/nirs
sub-19/nirs/sub-19_coordsystem.json
sub-19/nirs/sub-19_optodes.tsv
sub-19/nirs/sub-19_task-motorimagery_channels.tsv
sub-19/nirs/sub-19_task-motorimagery_events.tsv
sub-19/nirs/sub-19_task-motorimagery_nirs.json
sub-19/nirs/sub-19_task-motorimagery_nirs.snirf
sub-21
sub-21/nirs
sub-21/nirs/sub-21_coordsystem.json
sub-21/nirs/sub-21_optodes.tsv
sub-21/nirs/sub-21_task-motorimagery_channels.tsv
sub-21/nirs/sub-21_task-motorimagery_nirs.json
sub-21/nirs/sub-21_task-motorimagery_nirs.snirf
task-motorimagery_events.json
```
