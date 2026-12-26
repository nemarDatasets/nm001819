[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001819-blue)](https://doi.org/10.82901/nemar.nm001819)

# Motor imagery EEG data of the same joint

Three-class motor imagery EEG from seven participants, recorded with an Emotiv EPOC+ headset (14 EEG electrodes, international 10-20 system, 128 Hz), with CMS and DRL reference electrodes. The task involved imagining shoulder abduction, extension or flexion.

## Source

Zenodo, record 4699203, https://zenodo.org/records/4699203, DOI 10.5281/zenodo.4699203, license CC BY 4.0. The only upstream file is dataset.zip.

The accompanying paper, [Li et al. (2021)](https://doi.org/10.7717/peerj.12027), cites this deposit in its data availability statement.

## Recording scope

Each of the seven participant folders corresponds to one participant in participants.tsv. The 427 BrainVision recordings total 2,236 seconds (37.3 minutes). Three participants have 60 recordings each, two have 61 each, one has 62 and one has 63.

The paper describes 60 trials per participant for classifier training (420 in total). The archive contains seven additional recordings by count. It does not identify the training subset. All recordings are included, including one two-second recording. Runs are four, five or six seconds long otherwise.

## Conversion

The archive contains 415 EEG EDF files and 421 EEG CSV files. Of these, 409 EDF and CSV pairs have matching participant and acquisition time. Each pair contributes one run from the EDF. Six EDF files and twelve CSV files have no counterpart and each contributes one run. The conversion omits 11 separate motion EDF files and the original archive.

Each run retains the 14 EEG channels in microvolts, GYROX, GYROY and the INTERPOLATED flag. The conversion omits sample counters, contact quality, markers, sync and timestamps. It removes acquisition dates and times and preserves the device DC offset without filtering, re-referencing or resampling. Acquisition and stored sampling rates are both 128 Hz.

## Task and events

`task-motorimagery` covers all three shoulder imagery conditions. `run-NN` orders recordings by acquisition time within a participant. The paper describes randomized cues. The EDF marker channels are zero and the archive provides no class key or cue times relative to these short files. No class assignments or events tables were inferred.

## Ethics

Li et al. (2021), experimental methods, https://doi.org/10.7717/peerj.12027

> All subjects had given written informed consent before the experiment. The study was approved by the Scientific Research Ethics and Technology Safety committee of Northeast Electric Power University.

## Channel count and directory layout

- **Channels per recording:** 17 channels per recording (verified from `*_channels.tsv` sidecars).
- **Directory layout:**
  - `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`: BIDS root metadata and license.
  - `sub-*/`: subject directories containing BIDS recordings, sidecars, and channel tables (no events.tsv tables are included).
  - `derivatives/neuralreport/`: automated signal-quality report tracked in regular Git.

## Channel quality and constant-signal annotations

- All 427 recordings were scanned for constant/flat channels (`std == 0` or `ptp == 0`).
- **`sub-07_task-motorimagery_run-11`:** channel `T8` has a constant signal and is marked `status=bad` (`status_description=constant signal`) in its `*_channels.tsv`.
- **All 427 recordings:** the `INTERPOLATED` channel is constant and is marked `status=bad` (`status_description=constant signal`) in every `*_channels.tsv`. All other channels are marked `status=good` (`status_description=n/a`).
