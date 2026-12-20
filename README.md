# Effects of empathy on emotional responses to Pipa music (behavioural and fNIRS data)

NEMAR BIDS release of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Subjective indicators were measured using a three-dimensional model of emotion (potency, energy arousal, tension) and a categorical model (6 basic emotions, 9 aesthetic emotions) to measure the results of musical emotional responses. Subjective indicators were measured using a three-dimensional [...]


## Citation and contact

Ge, Qiong, Li, Xu, Meiqi Yu, Quanwei Shen, HuilingZhou, Jiamei Lu. "Effects of empathy on emotional responses to Pipa music (behavioural and fNIRS data)". https://www.scidb.cn/en/detail?dataSetId=08be4b5830104bcfa4d337a07a62a777. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source

- Repository: sciencedb (sciencedb:670f27aa129fd9344a03237b)
- Dataset DOI: https://doi.org/10.57760/sciencedb.14924
- URL: https://www.scidb.cn/en/detail?dataSetId=08be4b5830104bcfa4d337a07a62a777
- Creators (repository metadata): Ge, Qiong; Li, Xu; Meiqi Yu; Quanwei Shen; HuilingZhou; Jiamei Lu
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.12074/202411.00062 [dataset config (reviewed)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence declared by the source repository).
- Ethics approvals recorded in dataset_description.json: 上海师范大学伦理委员会 (2023 No. 083).


## At a glance

- 45 participant(s); 45 SNIRF recording(s); task(s): music; device (sidecar): NIRx Medizintechnik GmbH NIRScoutX 64x32; sampling 2.60417 Hz (conversion is converted from upstream recordings; details in Conversion below).

## Contents of this copy

- Recordings converted: 45 of 45 selected (nirx files in the release); subjects: 45; total duration: 26.858 h.
- fNIRS recording files found by the census, by format: {'nirx': 45}. Only the nirx files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 486, 'nirs': 48, 'edat3': 46, 'sav': 1}. They stay available from the source repository.
- Not converted: folder 20 (no .wl1/.wl2 light-intensity files; its Homer .nirs copy is not used), the Homer .nirs copies of the other folders (same light intensities as the .wl1/.wl2 files: checked on folder 1, first samples equal), the NIRx side files (.avg, .dat, .inf, .set, .tpl, _config.txt, _probeInfo.mat, _nirsInfo.mat, digpts.txt), the Detectors/, Conditions/ and nirsSPM/ folders (nirsSPM condition files and HbO results), the E-Prime .edat3 files and the behavioural/participant table (.sav). They stay available from the source repository.
- Tasks (BIDS task labels): music.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 7290}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 45 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. Source participant codes are preserved as anonymized BIDS subject labels; no separate crosswalk table is shipped.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: NIRx export: events from hdr; positions (probeInfo.mat) not converted; events.tsv from the release file <recording>.evt next to each .hdr (NIRx evt rows: sample index + 8 trigger bits, code = bit 1 + 2 x bit 2 + 4 x bit 3 ...; onset = sample index / 2.604167 Hz from the first sample, as MNE's NIRx reader does). Every one of the 45 .evt files holds the same sequence: code 1 once (first marker), code 3 14 times, codes 2 and 4 7 times each (sub-33 and sub-43: one code 3 is a code 7). The NIRStar header [Markers] list (the online trigger log) differs from the .evt in most recordings (other codes 1-29, missing or extra markers); it stays in the SNIRF stim groups as recorded.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 760.0, 850.0 | every NIRStar header <recording>.hdr of the release (49 headers incl. folder 20 and the duplicate folders 44-46), [ImagingParameters] Wavelengths | Wavelengths="760 850" | stated |
| Sampling frequency (Hz) | 2.604167 | every NIRStar header <recording>.hdr of the release, [ImagingParameters] SamplingRate | SamplingRate=2.604167 | stated |
| Device | NIRx NIRScoutX 64x32 (NIRStar 15.2), LED sources, 24 sources x 24 detectors | every NIRStar header <recording>.hdr of the release, [GeneralInfo] and [ImagingParameters] | Device="NIRScoutX 64x32" Source="LED" NIRStar="15.2" Sources=24 Detectors=24 | stated |
| Channel kinds | raw CW light intensity (SNIRF dataType 1, NIRSCWAMPLITUDE) per source-detecto... | release NIRStar files .hdr/.wl1/.wl2; scripts/fnirs_bids/readers.py read_nirx | [DataStructure] S-D-Key with 576 source-detector entries; .wl1 of folder 1: 6215 rows x 576 columns | stated |
| Channel layout | 81 source-detector channels selected by the header S-D-Mask (162 SNIRF channe... | every NIRStar header <recording>.hdr S-D-Mask; paper abstract | paper: "fNIRS was used to record the concentration of oxyhemoglobin (HbO) across 81 channels of the whole brain"; Homer .nirs SD.MeasList 162 rows | stated |

- Wavelengths (nm): Homer .nirs copies agree: SD.Lambda = [760 850] (folders 1 and 20 checked)
- Sampling frequency (Hz): 24 time-multiplexed sources (Steps=24); Homer .nirs time step 0.384 s = 2.60417 Hz. The paper abstract does not state a rate.
- Device: Paper: Ge Q., Li X., Yu M., Shen Q., Zhou H., Lu J. (2024) 'The effect of empathy on emotional response to Pipa music: Evidence from fNIRS', ChinaXiv:202411.00062, doi:10.12074/202411.00062 (abstract read; full text not retrievable on 2026-11)
- Channel kinds: The paper analysed HbO only; no Hb values are in the converted files.
- Channel layout: ChanDis in the header lists 30.0 mm for all 81 channels (NIRStar default, not measured distances)

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 1305 events over all runs, one events.tsv per run with events. For 45 runs the events come from release files other than the recording file or from the schedule the release states (see the notes below); the SNIRF stim groups are kept as in the source.
- 1 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- trial_type is the NIRx trigger code of the release .evt files (1, 2, 3, 4; one 7 in sub-33 and sub-43). The release does not define the codes. Paper: 14 Pipa excerpts, 7 of positive and 7 of negative emotional valence, each followed by ratings; codes 2 and 4 occur 7 times each and code 3 14 times, but the mapping of codes to valence or to excerpt and rating periods is not stated. Event durations are not stated (n/a).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 16; 20; 4; 1; 17; 18; 19; 2; 21; 22; 23; 3.

## Known gaps

- folder 20 has no NIRx light-intensity files (.wl1/.wl2) in the release: 45 of the 46 participant folders are converted; the paper reports 49 participants.
- group (high / low empathy) and demographics are in the release SPSS table (.sav) and are not joined to participants.tsv.
- optode positions are not converted: the release has the NIRx template positions of the probe (probeInfo.mat, digpts.txt), the same for every participant; the NIRx .hdr/.wl files hold none.
- the SNIRF stim groups hold the NIRStar header markers as recorded online; events.tsv holds the release .evt events (see Events).

## Source data, code and quality checks (version 1.0.1)

- sourcedata/sciencedb_670f27aa129fd9344a03237b/: provenance and manifest files from the source release (redundant raw NIRx/E-Prime/SPSS files carrying day-level acquisition dates omitted; available at https://doi.org/10.57760/sciencedb.14924) (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 1 outlier recordings.
- Paper (not included as PDF: licence/availability): https://doi.org/10.12074/202411.00062
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 45 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.


## Directory layout

- `sub-01/` .. `sub-46/` (`45` subjects): BIDS subject directories holding recording files, sidecar JSONs, channels, events, and montage tables.
- `participants.tsv`, `participants.json`: Participant metadata for all `45` subjects.
- `derivatives/neuralreport/`: 4-file NeuralReport QC summary.
- `dataset_description.json`, `CHANGES`, `README.md`: Root BIDS metadata.
