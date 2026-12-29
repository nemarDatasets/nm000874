[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000874-blue)](https://doi.org/10.82901/nemar.nm000874)

# Effects of empathy on emotional responses to Pipa music (behavioural and fNIRS data)

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25.

This copy contains only the fNIRS recordings. The behavioural data named in the title are not included; the source release holds them in a separate SPSS file.

NEMAR BIDS-NIRS release of the ScienceDB dataset identified by DOI [10.57760/sciencedb.14924](https://doi.org/10.57760/sciencedb.14924). The dataset is licensed CC-BY-4.0.

## At a glance

- Subjects: **45** (`sub-01` through `sub-46`, with `sub-20` absent).
- Sessions: no session labels; recordings are organized under each subject.
- Recordings: **45** task-music SNIRF recordings.
- Device: NIRx Medizintechnik GmbH NIRScoutX 64x32.
- Sampling rate: **2.6 Hz** (`2.60417` in every `*_nirs.json` sidecar).
- Channels: **162** for every recording.

## Recording metadata

Every recording has 162 channels and the same `SamplingFrequency`: `2.60417` Hz, as recorded in its `*_nirs.json` sidecar. The 45 recordings are `sub-01_task-music` through `sub-46_task-music`, excluding `sub-20_task-music`.

## Source and citation

- Source dataset: ScienceDB, version `1`, DOI [10.57760/sciencedb.14924](https://doi.org/10.57760/sciencedb.14924).
- Source URL: https://www.scidb.cn/en/detail?dataSetId=08be4b5830104bcfa4d337a07a62a777
- Authors: Ge, Qiong; Li, Xu; Meiqi Yu; Quanwei Shen; HuilingZhou; Jiamei Lu.
- Associated paper: [10.12074/202411.00062](https://doi.org/10.12074/202411.00062).
- Licence: CC-BY-4.0 ([legal code](https://creativecommons.org/licenses/by/4.0/legalcode)).

## Conversion notes

The 45 NIRx exports were converted to SNIRF 1.1 without filtering, resampling, cropping, or rescaling. Event tables preserve converted trigger events. Optode coordinates are unavailable in the source recordings and are represented as `n/a` in the optode tables.

Conversion code and quality-control reports are under `code/`; the NeuralReport summary is under `derivatives/neuralreport/`.

## Notes on Converted Runs and Channel Quality

- Folder 20 has no NIRx light-intensity files (`.wl1`/`.wl2`) in the release, so 45 of the 46 participant folders are converted (the 46th source run has no signal files).
- In `sub-17`, four channels (0-indexed channels 36, 37, 40, and 41) have very weak signal amplitude (~0.5%–1.3% of the median) and are marked `bad` with `status_description: "very weak signal"` in `sub-17/nirs/sub-17_task-music_channels.tsv`.
- In `sub-42`, `S5_D7` at 760 and 850 nm receives only about 0.5% of the typical light of the recording. Both rows stay `good`, because a heartbeat cannot be tested reliably at a sampling rate of 2.6 Hz. Check them before use.
