[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001232-blue)](https://doi.org/10.82901/nemar.nm001232)

# Data for: "Wild lab: A naturalistic free viewing experiment reveals previously unknown EEG signatures of face processing"

## What this dataset is

BIDS (derivative) EEG dataset: Data for: "Wild lab: A naturalistic free viewing experiment reveals previously unknown EEG signatures of face processing". This deposit contains 20 participant(s); 40 EEG recording(s) across tasks `classiclab` and `wildlab`. Source record: https://doi.gin.g-node.org/10.12751/g-node.ve847p (doi:10.12751/g-node.ve847p, version 1.0; note that DataCite omits a trailing period inside the quote whereas `datacite.yml` in the GIN repository ends with a period).

## Task and Label Key

- **`classiclab` (`WildLab_setsLab`)**: Passive central fixation presentation of faces, objects, and cars (1,280 trials across 8 blocks; stimulus triggers `1`-`5` per `code/unfold/unfold_lab.m` on `https://gin.g-node.org/agert/WildLab`).
- **`wildlab` (`WildLab_setsWildLab`)**: Naturalistic free viewing of 171 natural shopping-centre scenes synchronized with 500 Hz EyeLink 1000 eye tracking (`WildLab`; scene stimulus triggers `1`-`171` and 36 ROI fixation transitions `<prev>to<curr>` across `HF`, `HH`, `NH`, `OL`, `OS`, `None` per `code/unfold/unfold_freeviewing.m`).
- **Control & Eye Markers**: `180` = stimulus offset, `200` = experiment start, `255` = experiment stop (per `unfold_lab.m` / `unfold_freeviewing.m`); `L_*` / `R_*` = merged left/right-eye EyeLink events; `notintrial` = eye event outside active trial; `__` / `boundary` = EEGLAB recording/discontinuity markers; codes `212`, `213`, and `214` appear in the upstream event stream without documentation in `unfold_*.m` and are labelled `not documented upstream` in `events.json`.

## Scope and conversion

Converted all 40 continuous preprocessed EEGLAB recordings (`3_ITW_*_channelrejTriggersXensor.set/.fdt`) across all 20 participants (`sub-08`, `sub-09`, `sub-29..36`, `sub-38..41`, `sub-44`, `sub-45`, `sub-48`, `sub-51..53`) from https://doi.gin.g-node.org/10.12751/g-node.ve847p (doi:10.12751/g-node.ve847p, version 1.0) to BIDS BrainVision (`binary_float32`) using MNE-BIDS (`DatasetType`: `derivative`). Per doi:10.1111/ejn.15824, raw 1024 Hz EEG (ANT WaveGuard 128 + TMSi Refa8, reference Cz) was synchronized with 500 Hz EyeLink 1000 eye tracking via EYE-EEG v0.8, downsampled to 512.0 Hz, high-pass filtered at 0.1 Hz (recorded in `SoftwareFilters`), channel-rejected, and annotated with Xensor digitized electrode locations. Converting to BIDS BrainVision omits embedded MATLAB workstation filepath strings in upstream `.set` headers, and acquisition timestamps were cleared (`acq_time = n/a`). Upstream `WildLab_unfold.zip` deconvolution outputs and MATLAB scripts were excluded.

## Citation and contact

Anna L. Gert, Benedikt V. Ehinger, Silja Timm, Tim C. Kietzmann, Peter König. "Data for: "Wild lab: A naturalistic free viewing experiment reveals previously unknown EEG signatures of face processing"". https://doi.gin.g-node.org/10.12751/g-node.ve847p (doi:10.12751/g-node.ve847p). Associated publication: https://doi.org/10.1111/ejn.15824.

## Licence and ethics

- Licence: `CC-BY-NC-SA-4.0` (matching the upstream GIN repository).
- Ethics (from doi:10.1111/ejn.15824, Participants; 23 participants recruited, 3 excluded for synchronization/ET hardware failures, 20 released: "All 20 participants (15 females and 5 males; age: 19 to 31) reported normal or corrected to normal visual acuity. Participants gave written consent and were unaware of the purpose of the study. They received an hourly reward of either €8.84 or course credits. The study was approved by the local ethics committee (Osnabrück University, 55/10).").

## At a glance

- 20 participant(s); 40 EEG recording(s); tasks: `classiclab`, `wildlab`; sampling 512.0 Hz; total measured duration 34.73 hours.
