# Both Knees fNIRS MI dataset

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of `12` continuous-wave fNIRS recording(s) across `12` participant(s) (`0.6069` hours) from `10.6084/m9.figshare.29979529.v1` (Version `1`, `CC-BY-4.0`), accompanying `10.3389/frobt.2025.1695169`.

- **Cohort and recordings (`12` participant(s), `12` SNIRF recording(s), `0.6069` hours):** Converts all `12` raw continuous-wave `bilateral knee (`Both Knees`)` motor-imagery (`task-motorimagery`) fNIRS recordings from the pinned Figshare deposit (`10.6084/m9.figshare.29979529.v1`), representing the `12`-participant `bilateral knee (`Both Knees`)` release subset of the `22`-participant multi-joint cohort (`21` healthy adults plus `1` participant with a right above-knee amputation) described in `https://doi.org/10.3389/frobt.2025.1695169`. Acquired on a NIRx NIRSport2 system at `10.1725 Hz` across `8` sources and `8` detectors (`20` source-detector pairs measured at `760.0` nm and `850.0` nm = `40` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`). SNIRF `MeasurementDate` tags are coarsened to `January 1` of the recording year (`YYYY-01-01`). Includes `derivatives/fnirs-montage/` and a 4-file regular-Git `derivatives/neuralreport/` quality-control summary. NeuralReport QC (`derivatives/neuralreport/`): `qc_passed=True` (`12/12` SNIRF recordings loaded).
- **Omitted upstream files:** Native NIRx `.zip` source archives (containing `.roh`, `.acc`, `.wl1`, `.wl2`, and `_config.hdr` headers with day-level acquisition dates and clock timestamps), duplicate Homer `.nirs` and filtered derivative `.snirf` copies, `_probeInfo.mat` and `_lsl.tri` auxiliary files, `.csv`/`.xlsx` summary tables, and internal omitted historical sourcedata directory crosswalk files are omitted from this BIDS repository and remain available at `https://doi.org/10.6084/m9.figshare.29979529.v1`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman (2025). "Both Knees fNIRS MI dataset". Figshare, Version 1, https://doi.org/10.6084/m9.figshare.29979529.v1 (`CC-BY-4.0`). (Figshare author display names list first creator as Hammad Nazeer / Hammad Gilani.)
- **Published study (`ReferencesAndLinks`):** Khan, H., Minhas, H. S., Naseer, N., Nazeer, H., & Mirtaheri, P. (2025). *Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks*. *Frontiers in Robotics and AI*, https://doi.org/10.3389/frobt.2025.1695169.

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.6084/m9.figshare.29979529.v1` Version `1` and covering the converted BIDS-NIRS files and `derivatives/neuralreport/`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2021/03/003)."`; `"Ethical approval for the study was granted by the Ethical Committee at Air University (Approval No. AU/EA/2023/02/008)."` (see `10.3389/frobt.2025.1695169`).


## Directory layout

- `sub-01/` .. `sub-21/` (`12` subjects): BIDS subject directories holding SNIRF recording files, sidecar JSONs, channels, events, and optode tables.
- `participants.tsv`, `participants.json`: Participant metadata for all `12` subjects.
- `derivatives/neuralreport/`: 4-file NeuralReport QC summary.
- `dataset_description.json`, `CHANGES`, `LICENSE`, `README.md`: Root BIDS metadata.
