[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000778-blue)](https://doi.org/10.82901/nemar.nm000778)

# Both Knees fNIRS MI dataset

## Overview

BIDS-NIRS (BIDS 1.10.0, raw SNIRF 1.1) dataset from exactly 12 subjects, with no sessions, and exactly 12 continuous-wave fNIRS recordings for task-motorimagery. Each recording has exactly 40 channels and a sampling rate of 10.17 Hz (10.1725 Hz in sidecars). The source deposit is Figshare 10.6084/m9.figshare.29979529.v1 (Version 1), licensed CC-BY-4.0.

The recordings were acquired with a NIRx NIRSport2 using 8 sources, 8 detectors, 20 source-detector pairs, and wavelengths 760 nm and 850 nm. All 12 SNIRF files were rebuilt in HDF5 write mode with fixed placeholder measurement metadata (MeasurementDate = 1985-01-01, MeasurementTime = 00:00:00) and BIDS SubjectID labels (sub-<label>); no original recording dates or times are retained. The repository also contains the fNIRS montage derivative and a four-file NeuralReport quality-control summary under `derivatives/neuralreport/`.

## Recording inventory

There are exactly 12 subjects (`sub-01, sub-03, sub-07, sub-08, sub-10, sub-11, sub-15, sub-16, sub-17, sub-18, sub-19, sub-21`), no sessions, and exactly 12 recordings. While the associated publication describes a larger 22-participant study (the remaining participant labels are distributed separately), this Figshare release (`10.6084/m9.figshare.29979529.v1`) contains only these 12 participant labels.

All recordings use task `motorimagery`; each has 40 channel rows and a 10.1725 Hz sidecar sampling rate. Eleven of the 12 recordings have `*_events.tsv` files totaling 162 events (numeric `trial_type` trigger codes preserved from the source SNIRF stim groups: `0` = 96 occurrences [8 in sub-01/07/11, 9 in sub-03/08/10/15/16/17/18/19], `1` = 33 [3 per run], `2` = 33 [3 per run]; see `task-motorimagery_events.json`). `sub-21` has no `*_events.tsv` file because no stimulus markers were present in the source recording (it is retained as deposited). It also lacks the six motion channels (`aux`: three accelerometer and three gyroscope axes) that the other 11 SNIRF files contain. The source files do not explain what the trigger codes `0`, `1` and `2` stand for, so this copy gives them no meaning.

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

Ethical approval was granted by the Ethical Committee at Air University. The [associated paper](https://doi.org/10.3389/frobt.2025.1695169) gives two approval numbers: AU/EA/2021/03/003 in the participants section and AU/EA/2023/02/008 in the ethics statement. It also reports written informed consent of all participants. Both numbers are recorded in `dataset_description.json`.

## Directory layout

The repository contains the BIDS-NIRS root files, 12 subject `nirs/` directories, conversion and QC code under `code/`, and montage and NeuralReport derivatives under `derivatives/`.
