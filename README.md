# Effects of empathy on emotional responses to Pipa music (behavioural and fNIRS data)

NEMAR BIDS-NIRS release of the ScienceDB dataset identified by DOI [10.57760/sciencedb.14924](https://doi.org/10.57760/sciencedb.14924). The dataset is licensed CC-BY-4.0.

## At a glance

- Subjects: **45** (`sub-01` through `sub-46`, with `sub-20` absent).
- Sessions: **0** session labels; recordings are organized directly under each subject.
- Recordings: **45** task-music SNIRF recordings.
- Device: NIRx Medizintechnik GmbH NIRScoutX 64x32.
- Sampling rate: **2.60417 Hz for every recording**.
- Channel count: **162 channels for every recording**.

## Recording metadata

Every recording has the same channel count and sampling rate:

| Recording | Channels | Sampling rate (Hz) |
|---|---:|---:|
| `sub-01_task-music` | 162 | 2.60417 |
| `sub-02_task-music` | 162 | 2.60417 |
| `sub-03_task-music` | 162 | 2.60417 |
| `sub-04_task-music` | 162 | 2.60417 |
| `sub-05_task-music` | 162 | 2.60417 |
| `sub-06_task-music` | 162 | 2.60417 |
| `sub-07_task-music` | 162 | 2.60417 |
| `sub-08_task-music` | 162 | 2.60417 |
| `sub-09_task-music` | 162 | 2.60417 |
| `sub-10_task-music` | 162 | 2.60417 |
| `sub-11_task-music` | 162 | 2.60417 |
| `sub-12_task-music` | 162 | 2.60417 |
| `sub-13_task-music` | 162 | 2.60417 |
| `sub-14_task-music` | 162 | 2.60417 |
| `sub-15_task-music` | 162 | 2.60417 |
| `sub-16_task-music` | 162 | 2.60417 |
| `sub-17_task-music` | 162 | 2.60417 |
| `sub-18_task-music` | 162 | 2.60417 |
| `sub-19_task-music` | 162 | 2.60417 |
| `sub-21_task-music` | 162 | 2.60417 |
| `sub-22_task-music` | 162 | 2.60417 |
| `sub-23_task-music` | 162 | 2.60417 |
| `sub-24_task-music` | 162 | 2.60417 |
| `sub-25_task-music` | 162 | 2.60417 |
| `sub-26_task-music` | 162 | 2.60417 |
| `sub-27_task-music` | 162 | 2.60417 |
| `sub-28_task-music` | 162 | 2.60417 |
| `sub-29_task-music` | 162 | 2.60417 |
| `sub-30_task-music` | 162 | 2.60417 |
| `sub-31_task-music` | 162 | 2.60417 |
| `sub-32_task-music` | 162 | 2.60417 |
| `sub-33_task-music` | 162 | 2.60417 |
| `sub-34_task-music` | 162 | 2.60417 |
| `sub-35_task-music` | 162 | 2.60417 |
| `sub-36_task-music` | 162 | 2.60417 |
| `sub-37_task-music` | 162 | 2.60417 |
| `sub-38_task-music` | 162 | 2.60417 |
| `sub-39_task-music` | 162 | 2.60417 |
| `sub-40_task-music` | 162 | 2.60417 |
| `sub-41_task-music` | 162 | 2.60417 |
| `sub-42_task-music` | 162 | 2.60417 |
| `sub-43_task-music` | 162 | 2.60417 |
| `sub-44_task-music` | 162 | 2.60417 |
| `sub-45_task-music` | 162 | 2.60417 |
| `sub-46_task-music` | 162 | 2.60417 |

## Source and citation

- Source dataset: ScienceDB, version `1`, DOI [10.57760/sciencedb.14924](https://doi.org/10.57760/sciencedb.14924).
- Source URL: https://www.scidb.cn/en/detail?dataSetId=08be4b5830104bcfa4d337a07a62a777
- Authors: Ge, Qiong; Li, Xu; Meiqi Yu; Quanwei Shen; HuilingZhou; Jiamei Lu.
- Associated paper: [10.12074/202411.00062](https://doi.org/10.12074/202411.00062).
- Licence: CC-BY-4.0 ([legal code](https://creativecommons.org/licenses/by/4.0/legalcode)).

## Conversion notes

The 45 NIRx exports were converted to SNIRF 1.1 without filtering, resampling, cropping, or rescaling. Channel tables contain 162 channels per recording. Event tables preserve the converted trigger events. Optode coordinates are unavailable in the source recordings and are represented as `n/a` in the optode tables.

The retained `sourcedata/` directory contains provenance manifests and one source table; the source-release manifests describe additional files omitted from this copy. The conversion code and quality-control reports are retained under `code/`, and the NeuralReport summary is retained under `derivatives/neuralreport/`.

## Directory layout

The following is the complete working-tree inventory, excluding Git internals:

- `.bidsignore`
- `.gitattributes`
- `.github/`
- `.github/workflows/`
- `.github/workflows/bids-validation.yml`
- `.github/workflows/pr-merge.yml`
- `.github/workflows/version-check.yml`
- `.gitignore`
- `.nemar/`
- `.nemar/metadata.json`
- `CHANGES`
- `LICENSE`
- `README.md`
- `code/`
- `code/README`
- `code/conversion/`
- `code/conversion/inputs/`
- `code/conversion/inputs/census_row.json`
- `code/conversion/inputs/plan_row.json`
- `code/conversion/reproduce.py`
- `code/conversion/requirements.txt`
- `code/conversion/run.sh`
- `code/conversion/scripts/`
- `code/conversion/scripts/fnirs500/`
- `code/conversion/scripts/fnirs500/census.py`
- `code/conversion/scripts/fnirs500/census_build.py`
- `code/conversion/scripts/fnirs500/census_curation.py`
- `code/conversion/scripts/fnirs500/census_fields.py`
- `code/conversion/scripts/fnirs500/census_meta.py`
- `code/conversion/scripts/fnirs500/census_positions.py`
- `code/conversion/scripts/fnirs500/classify.py`
- `code/conversion/scripts/fnirs500/common.py`
- `code/conversion/scripts/fnirs500/containers_report.py`
- `code/conversion/scripts/fnirs500/download.py`
- `code/conversion/scripts/fnirs500/figshare_details.py`
- `code/conversion/scripts/fnirs500/harvest_sources.py`
- `code/conversion/scripts/fnirs500/literature500.py`
- `code/conversion/scripts/fnirs500/manifest.py`
- `code/conversion/scripts/fnirs500/merge_extra.py`
- `code/conversion/scripts/fnirs500/next_wave.py`
- `code/conversion/scripts/fnirs500/open_containers.py`
- `code/conversion/scripts/fnirs500/osf_children.py`
- `code/conversion/scripts/fnirs500/papers_collect.py`
- `code/conversion/scripts/fnirs500/papers_exa.py`
- `code/conversion/scripts/fnirs500/papers_extract.py`
- `code/conversion/scripts/fnirs500/papers_lib.py`
- `code/conversion/scripts/fnirs500/papers_link.py`
- `code/conversion/scripts/fnirs500/report.py`
- `code/conversion/scripts/fnirs500/resolve_urls.py`
- `code/conversion/scripts/fnirs500/verify.py`
- `code/conversion/scripts/fnirs500/zenodo_harvest.py`
- `code/conversion/scripts/fnirs500/zenodo_probe.py`
- `code/conversion/scripts/fnirs500/zenodo_report.py`
- `code/conversion/scripts/fnirs_bids/`
- `code/conversion/scripts/fnirs_bids/__init__.py`
- `code/conversion/scripts/fnirs_bids/bids_writer.py`
- `code/conversion/scripts/fnirs_bids/configs/`
- `code/conversion/scripts/fnirs_bids/configs/sciencedb_670f27aa129fd9344a03237b.json`
- `code/conversion/scripts/fnirs_bids/convert.py`
- `code/conversion/scripts/fnirs_bids/dataset_text.py`
- `code/conversion/scripts/fnirs_bids/facts.py`
- `code/conversion/scripts/fnirs_bids/gate.py`
- `code/conversion/scripts/fnirs_bids/model.py`
- `code/conversion/scripts/fnirs_bids/packet.py`
- `code/conversion/scripts/fnirs_bids/privacy.py`
- `code/conversion/scripts/fnirs_bids/readers.py`
- `code/conversion/scripts/fnirs_bids/readers_artinis.py`
- `code/conversion/scripts/fnirs_bids/readers_epochs.py`
- `code/conversion/scripts/fnirs_bids/readers_extra.py`
- `code/conversion/scripts/fnirs_bids/readers_shimadzu_omm.py`
- `code/conversion/scripts/fnirs_bids/readers_table.py`
- `code/conversion/scripts/fnirs_bids/readers_vendor.py`
- `code/conversion/scripts/fnirs_bids/snirf_io.py`
- `code/conversion/scripts/fnirs_bids/stage.py`
- `code/facts.json`
- `code/pipeline/`
- `code/pipeline/convert_gate.sh`
- `code/pipeline/enrich.py`
- `code/pipeline/enrich_paper.py`
- `code/pipeline/fnirs_datescan.py`
- `code/pipeline/fnirs_deposit.sh`
- `code/pipeline/loadcheck.py`
- `code/pipeline/qc.py`
- `code/pipeline/runner.sh`
- `code/processing/`
- `code/processing/README`
- `code/processing/config.py`
- `code/processing/fnirs_pipeline.py`
- `code/qc/`
- `code/qc/README`
- `code/qc/channels.json`
- `code/qc/recordings.tsv`
- `code/qc/units.json`
- `code/review/`
- `code/review/GATE.txt`
- `code/review/REVIEW_PASS.txt`
- `code/review/VERIFY_OK.txt`
- `code/review/conv_conversion_report.json`
- `code/review/conv_gate_report.json`
- `code/review/conv_validator.json`
- `code/review/loadcheck.json`
- `code/summary.json`
- `dataset_description.json`
- `derivatives/`
- `derivatives/neuralreport/`
- `derivatives/neuralreport/README.md`
- `derivatives/neuralreport/dataset_description.json`
- `derivatives/neuralreport/report.html`
- `derivatives/neuralreport/summary.json`
- `participants.json`
- `participants.tsv`
- `sourcedata/`
- `sourcedata/LICENCE-source.txt`
- `sourcedata/README`
- `sourcedata/sciencedb_670f27aa129fd9344a03237b/`
- `sourcedata/sciencedb_670f27aa129fd9344a03237b/EXCLUDED.tsv`
- `sourcedata/sciencedb_670f27aa129fd9344a03237b/MANIFEST.tsv`
- `sourcedata/sciencedb_670f27aa129fd9344a03237b/V1/`
- `sourcedata/sciencedb_670f27aa129fd9344a03237b/V1/行为和脑数据n=46 原始数据.sav`
- `sub-01/`
- `sub-01/nirs/`
- `sub-01/nirs/sub-01_coordsystem.json`
- `sub-01/nirs/sub-01_optodes.tsv`
- `sub-01/nirs/sub-01_task-music_channels.tsv`
- `sub-01/nirs/sub-01_task-music_events.tsv`
- `sub-01/nirs/sub-01_task-music_nirs.json`
- `sub-01/nirs/sub-01_task-music_nirs.snirf`
- `sub-02/`
- `sub-02/nirs/`
- `sub-02/nirs/sub-02_coordsystem.json`
- `sub-02/nirs/sub-02_optodes.tsv`
- `sub-02/nirs/sub-02_task-music_channels.tsv`
- `sub-02/nirs/sub-02_task-music_events.tsv`
- `sub-02/nirs/sub-02_task-music_nirs.json`
- `sub-02/nirs/sub-02_task-music_nirs.snirf`
- `sub-03/`
- `sub-03/nirs/`
- `sub-03/nirs/sub-03_coordsystem.json`
- `sub-03/nirs/sub-03_optodes.tsv`
- `sub-03/nirs/sub-03_task-music_channels.tsv`
- `sub-03/nirs/sub-03_task-music_events.tsv`
- `sub-03/nirs/sub-03_task-music_nirs.json`
- `sub-03/nirs/sub-03_task-music_nirs.snirf`
- `sub-04/`
- `sub-04/nirs/`
- `sub-04/nirs/sub-04_coordsystem.json`
- `sub-04/nirs/sub-04_optodes.tsv`
- `sub-04/nirs/sub-04_task-music_channels.tsv`
- `sub-04/nirs/sub-04_task-music_events.tsv`
- `sub-04/nirs/sub-04_task-music_nirs.json`
- `sub-04/nirs/sub-04_task-music_nirs.snirf`
- `sub-05/`
- `sub-05/nirs/`
- `sub-05/nirs/sub-05_coordsystem.json`
- `sub-05/nirs/sub-05_optodes.tsv`
- `sub-05/nirs/sub-05_task-music_channels.tsv`
- `sub-05/nirs/sub-05_task-music_events.tsv`
- `sub-05/nirs/sub-05_task-music_nirs.json`
- `sub-05/nirs/sub-05_task-music_nirs.snirf`
- `sub-06/`
- `sub-06/nirs/`
- `sub-06/nirs/sub-06_coordsystem.json`
- `sub-06/nirs/sub-06_optodes.tsv`
- `sub-06/nirs/sub-06_task-music_channels.tsv`
- `sub-06/nirs/sub-06_task-music_events.tsv`
- `sub-06/nirs/sub-06_task-music_nirs.json`
- `sub-06/nirs/sub-06_task-music_nirs.snirf`
- `sub-07/`
- `sub-07/nirs/`
- `sub-07/nirs/sub-07_coordsystem.json`
- `sub-07/nirs/sub-07_optodes.tsv`
- `sub-07/nirs/sub-07_task-music_channels.tsv`
- `sub-07/nirs/sub-07_task-music_events.tsv`
- `sub-07/nirs/sub-07_task-music_nirs.json`
- `sub-07/nirs/sub-07_task-music_nirs.snirf`
- `sub-08/`
- `sub-08/nirs/`
- `sub-08/nirs/sub-08_coordsystem.json`
- `sub-08/nirs/sub-08_optodes.tsv`
- `sub-08/nirs/sub-08_task-music_channels.tsv`
- `sub-08/nirs/sub-08_task-music_events.tsv`
- `sub-08/nirs/sub-08_task-music_nirs.json`
- `sub-08/nirs/sub-08_task-music_nirs.snirf`
- `sub-09/`
- `sub-09/nirs/`
- `sub-09/nirs/sub-09_coordsystem.json`
- `sub-09/nirs/sub-09_optodes.tsv`
- `sub-09/nirs/sub-09_task-music_channels.tsv`
- `sub-09/nirs/sub-09_task-music_events.tsv`
- `sub-09/nirs/sub-09_task-music_nirs.json`
- `sub-09/nirs/sub-09_task-music_nirs.snirf`
- `sub-10/`
- `sub-10/nirs/`
- `sub-10/nirs/sub-10_coordsystem.json`
- `sub-10/nirs/sub-10_optodes.tsv`
- `sub-10/nirs/sub-10_task-music_channels.tsv`
- `sub-10/nirs/sub-10_task-music_events.tsv`
- `sub-10/nirs/sub-10_task-music_nirs.json`
- `sub-10/nirs/sub-10_task-music_nirs.snirf`
- `sub-11/`
- `sub-11/nirs/`
- `sub-11/nirs/sub-11_coordsystem.json`
- `sub-11/nirs/sub-11_optodes.tsv`
- `sub-11/nirs/sub-11_task-music_channels.tsv`
- `sub-11/nirs/sub-11_task-music_events.tsv`
- `sub-11/nirs/sub-11_task-music_nirs.json`
- `sub-11/nirs/sub-11_task-music_nirs.snirf`
- `sub-12/`
- `sub-12/nirs/`
- `sub-12/nirs/sub-12_coordsystem.json`
- `sub-12/nirs/sub-12_optodes.tsv`
- `sub-12/nirs/sub-12_task-music_channels.tsv`
- `sub-12/nirs/sub-12_task-music_events.tsv`
- `sub-12/nirs/sub-12_task-music_nirs.json`
- `sub-12/nirs/sub-12_task-music_nirs.snirf`
- `sub-13/`
- `sub-13/nirs/`
- `sub-13/nirs/sub-13_coordsystem.json`
- `sub-13/nirs/sub-13_optodes.tsv`
- `sub-13/nirs/sub-13_task-music_channels.tsv`
- `sub-13/nirs/sub-13_task-music_events.tsv`
- `sub-13/nirs/sub-13_task-music_nirs.json`
- `sub-13/nirs/sub-13_task-music_nirs.snirf`
- `sub-14/`
- `sub-14/nirs/`
- `sub-14/nirs/sub-14_coordsystem.json`
- `sub-14/nirs/sub-14_optodes.tsv`
- `sub-14/nirs/sub-14_task-music_channels.tsv`
- `sub-14/nirs/sub-14_task-music_events.tsv`
- `sub-14/nirs/sub-14_task-music_nirs.json`
- `sub-14/nirs/sub-14_task-music_nirs.snirf`
- `sub-15/`
- `sub-15/nirs/`
- `sub-15/nirs/sub-15_coordsystem.json`
- `sub-15/nirs/sub-15_optodes.tsv`
- `sub-15/nirs/sub-15_task-music_channels.tsv`
- `sub-15/nirs/sub-15_task-music_events.tsv`
- `sub-15/nirs/sub-15_task-music_nirs.json`
- `sub-15/nirs/sub-15_task-music_nirs.snirf`
- `sub-16/`
- `sub-16/nirs/`
- `sub-16/nirs/sub-16_coordsystem.json`
- `sub-16/nirs/sub-16_optodes.tsv`
- `sub-16/nirs/sub-16_task-music_channels.tsv`
- `sub-16/nirs/sub-16_task-music_events.tsv`
- `sub-16/nirs/sub-16_task-music_nirs.json`
- `sub-16/nirs/sub-16_task-music_nirs.snirf`
- `sub-17/`
- `sub-17/nirs/`
- `sub-17/nirs/sub-17_coordsystem.json`
- `sub-17/nirs/sub-17_optodes.tsv`
- `sub-17/nirs/sub-17_task-music_channels.tsv`
- `sub-17/nirs/sub-17_task-music_events.tsv`
- `sub-17/nirs/sub-17_task-music_nirs.json`
- `sub-17/nirs/sub-17_task-music_nirs.snirf`
- `sub-18/`
- `sub-18/nirs/`
- `sub-18/nirs/sub-18_coordsystem.json`
- `sub-18/nirs/sub-18_optodes.tsv`
- `sub-18/nirs/sub-18_task-music_channels.tsv`
- `sub-18/nirs/sub-18_task-music_events.tsv`
- `sub-18/nirs/sub-18_task-music_nirs.json`
- `sub-18/nirs/sub-18_task-music_nirs.snirf`
- `sub-19/`
- `sub-19/nirs/`
- `sub-19/nirs/sub-19_coordsystem.json`
- `sub-19/nirs/sub-19_optodes.tsv`
- `sub-19/nirs/sub-19_task-music_channels.tsv`
- `sub-19/nirs/sub-19_task-music_events.tsv`
- `sub-19/nirs/sub-19_task-music_nirs.json`
- `sub-19/nirs/sub-19_task-music_nirs.snirf`
- `sub-21/`
- `sub-21/nirs/`
- `sub-21/nirs/sub-21_coordsystem.json`
- `sub-21/nirs/sub-21_optodes.tsv`
- `sub-21/nirs/sub-21_task-music_channels.tsv`
- `sub-21/nirs/sub-21_task-music_events.tsv`
- `sub-21/nirs/sub-21_task-music_nirs.json`
- `sub-21/nirs/sub-21_task-music_nirs.snirf`
- `sub-22/`
- `sub-22/nirs/`
- `sub-22/nirs/sub-22_coordsystem.json`
- `sub-22/nirs/sub-22_optodes.tsv`
- `sub-22/nirs/sub-22_task-music_channels.tsv`
- `sub-22/nirs/sub-22_task-music_events.tsv`
- `sub-22/nirs/sub-22_task-music_nirs.json`
- `sub-22/nirs/sub-22_task-music_nirs.snirf`
- `sub-23/`
- `sub-23/nirs/`
- `sub-23/nirs/sub-23_coordsystem.json`
- `sub-23/nirs/sub-23_optodes.tsv`
- `sub-23/nirs/sub-23_task-music_channels.tsv`
- `sub-23/nirs/sub-23_task-music_events.tsv`
- `sub-23/nirs/sub-23_task-music_nirs.json`
- `sub-23/nirs/sub-23_task-music_nirs.snirf`
- `sub-24/`
- `sub-24/nirs/`
- `sub-24/nirs/sub-24_coordsystem.json`
- `sub-24/nirs/sub-24_optodes.tsv`
- `sub-24/nirs/sub-24_task-music_channels.tsv`
- `sub-24/nirs/sub-24_task-music_events.tsv`
- `sub-24/nirs/sub-24_task-music_nirs.json`
- `sub-24/nirs/sub-24_task-music_nirs.snirf`
- `sub-25/`
- `sub-25/nirs/`
- `sub-25/nirs/sub-25_coordsystem.json`
- `sub-25/nirs/sub-25_optodes.tsv`
- `sub-25/nirs/sub-25_task-music_channels.tsv`
- `sub-25/nirs/sub-25_task-music_events.tsv`
- `sub-25/nirs/sub-25_task-music_nirs.json`
- `sub-25/nirs/sub-25_task-music_nirs.snirf`
- `sub-26/`
- `sub-26/nirs/`
- `sub-26/nirs/sub-26_coordsystem.json`
- `sub-26/nirs/sub-26_optodes.tsv`
- `sub-26/nirs/sub-26_task-music_channels.tsv`
- `sub-26/nirs/sub-26_task-music_events.tsv`
- `sub-26/nirs/sub-26_task-music_nirs.json`
- `sub-26/nirs/sub-26_task-music_nirs.snirf`
- `sub-27/`
- `sub-27/nirs/`
- `sub-27/nirs/sub-27_coordsystem.json`
- `sub-27/nirs/sub-27_optodes.tsv`
- `sub-27/nirs/sub-27_task-music_channels.tsv`
- `sub-27/nirs/sub-27_task-music_events.tsv`
- `sub-27/nirs/sub-27_task-music_nirs.json`
- `sub-27/nirs/sub-27_task-music_nirs.snirf`
- `sub-28/`
- `sub-28/nirs/`
- `sub-28/nirs/sub-28_coordsystem.json`
- `sub-28/nirs/sub-28_optodes.tsv`
- `sub-28/nirs/sub-28_task-music_channels.tsv`
- `sub-28/nirs/sub-28_task-music_events.tsv`
- `sub-28/nirs/sub-28_task-music_nirs.json`
- `sub-28/nirs/sub-28_task-music_nirs.snirf`
- `sub-29/`
- `sub-29/nirs/`
- `sub-29/nirs/sub-29_coordsystem.json`
- `sub-29/nirs/sub-29_optodes.tsv`
- `sub-29/nirs/sub-29_task-music_channels.tsv`
- `sub-29/nirs/sub-29_task-music_events.tsv`
- `sub-29/nirs/sub-29_task-music_nirs.json`
- `sub-29/nirs/sub-29_task-music_nirs.snirf`
- `sub-30/`
- `sub-30/nirs/`
- `sub-30/nirs/sub-30_coordsystem.json`
- `sub-30/nirs/sub-30_optodes.tsv`
- `sub-30/nirs/sub-30_task-music_channels.tsv`
- `sub-30/nirs/sub-30_task-music_events.tsv`
- `sub-30/nirs/sub-30_task-music_nirs.json`
- `sub-30/nirs/sub-30_task-music_nirs.snirf`
- `sub-31/`
- `sub-31/nirs/`
- `sub-31/nirs/sub-31_coordsystem.json`
- `sub-31/nirs/sub-31_optodes.tsv`
- `sub-31/nirs/sub-31_task-music_channels.tsv`
- `sub-31/nirs/sub-31_task-music_events.tsv`
- `sub-31/nirs/sub-31_task-music_nirs.json`
- `sub-31/nirs/sub-31_task-music_nirs.snirf`
- `sub-32/`
- `sub-32/nirs/`
- `sub-32/nirs/sub-32_coordsystem.json`
- `sub-32/nirs/sub-32_optodes.tsv`
- `sub-32/nirs/sub-32_task-music_channels.tsv`
- `sub-32/nirs/sub-32_task-music_events.tsv`
- `sub-32/nirs/sub-32_task-music_nirs.json`
- `sub-32/nirs/sub-32_task-music_nirs.snirf`
- `sub-33/`
- `sub-33/nirs/`
- `sub-33/nirs/sub-33_coordsystem.json`
- `sub-33/nirs/sub-33_optodes.tsv`
- `sub-33/nirs/sub-33_task-music_channels.tsv`
- `sub-33/nirs/sub-33_task-music_events.tsv`
- `sub-33/nirs/sub-33_task-music_nirs.json`
- `sub-33/nirs/sub-33_task-music_nirs.snirf`
- `sub-34/`
- `sub-34/nirs/`
- `sub-34/nirs/sub-34_coordsystem.json`
- `sub-34/nirs/sub-34_optodes.tsv`
- `sub-34/nirs/sub-34_task-music_channels.tsv`
- `sub-34/nirs/sub-34_task-music_events.tsv`
- `sub-34/nirs/sub-34_task-music_nirs.json`
- `sub-34/nirs/sub-34_task-music_nirs.snirf`
- `sub-35/`
- `sub-35/nirs/`
- `sub-35/nirs/sub-35_coordsystem.json`
- `sub-35/nirs/sub-35_optodes.tsv`
- `sub-35/nirs/sub-35_task-music_channels.tsv`
- `sub-35/nirs/sub-35_task-music_events.tsv`
- `sub-35/nirs/sub-35_task-music_nirs.json`
- `sub-35/nirs/sub-35_task-music_nirs.snirf`
- `sub-36/`
- `sub-36/nirs/`
- `sub-36/nirs/sub-36_coordsystem.json`
- `sub-36/nirs/sub-36_optodes.tsv`
- `sub-36/nirs/sub-36_task-music_channels.tsv`
- `sub-36/nirs/sub-36_task-music_events.tsv`
- `sub-36/nirs/sub-36_task-music_nirs.json`
- `sub-36/nirs/sub-36_task-music_nirs.snirf`
- `sub-37/`
- `sub-37/nirs/`
- `sub-37/nirs/sub-37_coordsystem.json`
- `sub-37/nirs/sub-37_optodes.tsv`
- `sub-37/nirs/sub-37_task-music_channels.tsv`
- `sub-37/nirs/sub-37_task-music_events.tsv`
- `sub-37/nirs/sub-37_task-music_nirs.json`
- `sub-37/nirs/sub-37_task-music_nirs.snirf`
- `sub-38/`
- `sub-38/nirs/`
- `sub-38/nirs/sub-38_coordsystem.json`
- `sub-38/nirs/sub-38_optodes.tsv`
- `sub-38/nirs/sub-38_task-music_channels.tsv`
- `sub-38/nirs/sub-38_task-music_events.tsv`
- `sub-38/nirs/sub-38_task-music_nirs.json`
- `sub-38/nirs/sub-38_task-music_nirs.snirf`
- `sub-39/`
- `sub-39/nirs/`
- `sub-39/nirs/sub-39_coordsystem.json`
- `sub-39/nirs/sub-39_optodes.tsv`
- `sub-39/nirs/sub-39_task-music_channels.tsv`
- `sub-39/nirs/sub-39_task-music_events.tsv`
- `sub-39/nirs/sub-39_task-music_nirs.json`
- `sub-39/nirs/sub-39_task-music_nirs.snirf`
- `sub-40/`
- `sub-40/nirs/`
- `sub-40/nirs/sub-40_coordsystem.json`
- `sub-40/nirs/sub-40_optodes.tsv`
- `sub-40/nirs/sub-40_task-music_channels.tsv`
- `sub-40/nirs/sub-40_task-music_events.tsv`
- `sub-40/nirs/sub-40_task-music_nirs.json`
- `sub-40/nirs/sub-40_task-music_nirs.snirf`
- `sub-41/`
- `sub-41/nirs/`
- `sub-41/nirs/sub-41_coordsystem.json`
- `sub-41/nirs/sub-41_optodes.tsv`
- `sub-41/nirs/sub-41_task-music_channels.tsv`
- `sub-41/nirs/sub-41_task-music_events.tsv`
- `sub-41/nirs/sub-41_task-music_nirs.json`
- `sub-41/nirs/sub-41_task-music_nirs.snirf`
- `sub-42/`
- `sub-42/nirs/`
- `sub-42/nirs/sub-42_coordsystem.json`
- `sub-42/nirs/sub-42_optodes.tsv`
- `sub-42/nirs/sub-42_task-music_channels.tsv`
- `sub-42/nirs/sub-42_task-music_events.tsv`
- `sub-42/nirs/sub-42_task-music_nirs.json`
- `sub-42/nirs/sub-42_task-music_nirs.snirf`
- `sub-43/`
- `sub-43/nirs/`
- `sub-43/nirs/sub-43_coordsystem.json`
- `sub-43/nirs/sub-43_optodes.tsv`
- `sub-43/nirs/sub-43_task-music_channels.tsv`
- `sub-43/nirs/sub-43_task-music_events.tsv`
- `sub-43/nirs/sub-43_task-music_nirs.json`
- `sub-43/nirs/sub-43_task-music_nirs.snirf`
- `sub-44/`
- `sub-44/nirs/`
- `sub-44/nirs/sub-44_coordsystem.json`
- `sub-44/nirs/sub-44_optodes.tsv`
- `sub-44/nirs/sub-44_task-music_channels.tsv`
- `sub-44/nirs/sub-44_task-music_events.tsv`
- `sub-44/nirs/sub-44_task-music_nirs.json`
- `sub-44/nirs/sub-44_task-music_nirs.snirf`
- `sub-45/`
- `sub-45/nirs/`
- `sub-45/nirs/sub-45_coordsystem.json`
- `sub-45/nirs/sub-45_optodes.tsv`
- `sub-45/nirs/sub-45_task-music_channels.tsv`
- `sub-45/nirs/sub-45_task-music_events.tsv`
- `sub-45/nirs/sub-45_task-music_nirs.json`
- `sub-45/nirs/sub-45_task-music_nirs.snirf`
- `sub-46/`
- `sub-46/nirs/`
- `sub-46/nirs/sub-46_coordsystem.json`
- `sub-46/nirs/sub-46_optodes.tsv`
- `sub-46/nirs/sub-46_task-music_channels.tsv`
- `sub-46/nirs/sub-46_task-music_events.tsv`
- `sub-46/nirs/sub-46_task-music_nirs.json`
- `sub-46/nirs/sub-46_task-music_nirs.snirf`
- `task-music_events.json`
