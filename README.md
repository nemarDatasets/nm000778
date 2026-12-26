# Both Knees fNIRS MI dataset

## Overview

BIDS-NIRS (BIDS 1.10.0, raw SNIRF 1.1) dataset from exactly 12 subjects, with no sessions, and exactly 12 continuous-wave fNIRS recordings for task-motorimagery. Each recording has exactly 40 channels and a sampling rate of 10.17 Hz (10.1725 Hz in sidecars). The source deposit is Figshare 10.6084/m9.figshare.29979529.v1 (Version 1), licensed CC-BY-4.0.

The recordings were acquired with a NIRx NIRSport2 using 8 sources, 8 detectors, 20 source-detector pairs, and wavelengths 760 nm and 850 nm. All 12 SNIRF files were rebuilt in HDF5 write mode with fixed placeholder measurement metadata (MeasurementDate = 1985-01-01, MeasurementTime = 00:00:00) and BIDS SubjectID labels (sub-<label>); no original recording dates or times are retained. The repository also contains the fNIRS montage derivative and a four-file NeuralReport quality-control summary under `derivatives/neuralreport/`.

## Recording inventory

There are exactly 12 subjects, no sessions, and exactly 12 recordings. All recordings use task `motorimagery`; each has 40 channel rows and a 10.1725 Hz sidecar sampling rate.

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

## Upstream citation

Please cite the original upstream dataset: Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman (2025), “Both Knees fNIRS MI dataset”, Figshare, Version 1, https://doi.org/10.6084/m9.figshare.29979529.v1.

The associated publication is Khan, H., Minhas, H. S., Naseer, N., Nazeer, H., & Mirtaheri, P. (2025), *Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks*, *Frontiers in Robotics and AI*, https://doi.org/10.3389/frobt.2025.1695169.

## Licence and ethics

The repository license is CC-BY-4.0, matching `dataset_description.json` and the official text in `LICENSE`.

Ethical approvals recorded in `dataset_description.json` were granted by the Ethical Committee at Air University under Approval No. AU/EA/2021/03/003 and AU/EA/2023/02/008.

## Directory layout

The repository contains the BIDS-NIRS root files, 12 subject `nirs/` directories, conversion and QC code under `code/`, and montage and NeuralReport derivatives under `derivatives/`.
