[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001127-blue)](https://doi.org/10.82901/nemar.nm001127)

# Raw EEG dataset for manuscript: Preserved sensory processing but hampered conflict detection when stimulus input is task-irrelevant

## Overview

BIDS-EEG (`BIDS 1.10.0`, `DatasetType: raw`) conversion of the `216` raw `24-bit` BioSemi `.bdf` recordings from **Raw EEG dataset for manuscript: Preserved sensory processing but hampered conflict detection when stimulus input is task-irrelevant** (`https://doi.org/10.21942/uva.14709420.v1`, `https://uvaauas.figshare.com/articles/dataset/Raw_EEG_dataset_for_manuscript_Preserved_sensory_processing_but_hampered_conflict_detection_when_stimulus_input_is_task-irrelevant/14709420`, `v1`, `CC-BY-4.0`), accompanying Nuiten, Canales-Johnson, Beerendonk, Nanuashvili, Fahrenfort, Bekinschtein, & van Gaal (2021, *eLife*, `10`, `e64431`, `https://doi.org/10.7554/eLife.64431`; preprint `https://doi.org/10.1101/2020.10.31.363192`).

## Cohort structure and subject/task/run label key (`48` participants, `216` BDFs, `104.18` hours)

The upstream UvA Figshare `v1` release distributes `6` behavioral tasks across two independent `24`-participant experiments (`48` distinct human participants in total, where Experiment 1 numbered participants `09`–`32` and Experiment 2 numbered participants `01`–`24`). To preserve strict one-person-per-`sub-*` identity (`48` participant directories, `216` BDF recordings, **`104.180716` hours** total):

- **Experiment 1 (`sub-exp1s09` to `sub-exp1s32`, `24` participants, `96` BDFs = `4` recordings/participant):**
  - **`task-cd1` (`run-0` pre-training, `run-1` post-training; `48` BDFs):** Auditory content discrimination task I (spoken Dutch `'links'`/`'rechts'` from left/right speakers; conflict task-relevant).
  - **`task-vrdm` (`run-0` pre-training, `run-1` post-training; `48` BDFs):** Vertical random-dot motion discrimination while task-irrelevant conflicting spoken `'links'`/`'rechts'` words play.
- **Experiment 2 (`sub-exp2s01` to `sub-exp2s24`, `24` participants, `120` BDFs = `5` recordings/participant; note `1` participant had `64.46%` artifact epochs and was excluded from downstream EEG analyses in *eLife* `e64431` leaving `N = 23` analyzed, while all `24` raw BDF sets are deposited upstream and converted here):**
  - **`task-vo` (`run-0` pre-training, `run-1` post-training; `48` BDFs):** Auditory volume oddball task (detect rare lower-volume oddballs among conflicting `'links'`/`'rechts'` stimuli).
  - **`task-cd2` (`run-0`; `24` BDFs):** Auditory content discrimination task II (`'links'`/`'rechts'` content judgment with central zero-coherence random dots).
  - **`task-ld` (`run-0`; `24` BDFs):** Auditory spatial location discrimination task (left vs. right speaker judgment ignoring spoken content).
  - **`task-hrdm` (`run-0`; `24` BDFs):** Horizontal random-dot motion discrimination while task-irrelevant conflicting `'links'`/`'rechts'` stimuli are presented.

## Acquisition and channel configuration

- **Hardware (`512.0 Hz`, University of Amsterdam, `50 Hz` mains):** Recorded with a `64`-channel **BioSemi ActiveTwo** system (`BioSemi B.V., Amsterdam, The Netherlands`) at `512.0 Hz` (`CMS/DRL` active common-mode reference; hardware sinc decimation low-pass filter `-3 dB` at `102.4 Hz`, recorded as `104.0 Hz` in BDF headers).
- **Channel types (`73` channels per BDF):** `66` `EEG` channels (`64` scalp `10-20` electrodes `Fp1`–`O2` plus left/right earlobe/mastoid offline-reference electrodes `M1` and `M2`, `uV`), `4` `EOG` channels (`HL`, `HR` outer canthi and `VU`, `VD` above/below left eye, `uV`), `2` unconnected BioSemi external `MISC` inputs (`ECD`, `ECU`), and `1` digital `TRIG` channel (`Status`).
- **Header dates and repository scope:** All `216` BDF headers carry anonymized start dates (`01.01.85`) and `*_scans.tsv` records `acq_time = n/a`. All `216` raw BDF recordings across both experiments (`96` Experiment 1 BDFs and `120` Experiment 2 BDFs) are converted here.

## Events

The `*_events.tsv` files (`208` of `216` runs; `8` Experiment 2 runs — `sub-exp2s13` `hrdm_run-0`/`vo_run-0`, `sub-exp2s17` all `5` runs, and `sub-exp2s24` `vo_run-1` — have `0` non-zero `Status` trigger transitions in the upstream BDF files) contain the `510,068` BioSemi `Status` trigger transitions (`bits 1–8`), and `task-*_events.json` documents the columns.
<!-- enrich_events -->

## Source, citation, licence, and ethics (`2026-12-06`)

- **Upstream dataset (`SourceDatasets`):** S.A. Nuiten (2021). *Raw EEG dataset for manuscript: Preserved sensory processing but hampered conflict detection when stimulus input is task-irrelevant* (`v1`). UvA/AUAS Figshare, `https://doi.org/10.21942/uva.14709420.v1` (`https://uvaauas.figshare.com/articles/dataset/Raw_EEG_dataset_for_manuscript_Preserved_sensory_processing_but_hampered_conflict_detection_when_stimulus_input_is_task-irrelevant/14709420`).
- **Associated publication:** Nuiten, S. A., et al. (2021). *eLife*, `10`, `e64431` (`https://doi.org/10.7554/eLife.64431`).
- **Licence:** `CC-BY-4.0` (Creative Commons Attribution 4.0 International, matching UvA Figshare `v1`; see `LICENSE`).
- **Ethics approval (`EthicsApprovals`):** `"This study was approved by the local ethics committee of the University of Amsterdam, and written informed consent was obtained from all participants after explanation of the experimental protocol."` (verbatim from Nuiten et al., 2021, *eLife* `e64431`, Materials and Methods / Ethics; UvA ethics project numbers `2015-BC-4687`, `2017-BC-8257`, `2019-BC-10711` in `https://doi.org/10.1101/2020.10.31.363192`).
