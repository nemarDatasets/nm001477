[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001477-blue)](https://doi.org/10.82901/nemar.nm001477)

# Performance Enhancement of a Brain-Computer Interface using High-Density Multi-Distance NIRS

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1038%2Fs41598--017--16639--0-blue)](https://doi.org/10.1038/s41598-017-16639-0)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.


## Citation and contact

Jaeyoung Shin, Jinuk Kwon, Jong-Kwan Choi, Chang-Hwan Im. "Performance Enhancement of a Brain-Computer Interface using High-Density Multi-Distance NIRS". https://figshare.com/articles/dataset/Performance_Enhancement_of_a_Brain-Computer_Interface_using_High-Density_Multi-Distance_NIRS/5606029. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: figshare (figshare:5606029)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.5606029.v1
- URL: https://figshare.com/articles/dataset/Performance_Enhancement_of_a_Brain-Computer_Interface_using_High-Density_Multi-Distance_NIRS/5606029
- Creators (repository metadata): Jaeyoung Shin; Jinuk Kwon; Jong-Kwan Choi; Chang-Hwan Im
- Publication year: 2017
- Licence stated by the source: CC-BY-4.0
- Associated paper: doi:10.1038/s41598-017-16639-0 [repository metadata (unknown)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching upstream Figshare record doi:10.6084/m9.figshare.5606029.v1).
- Ethics approvals recorded in dataset_description.json: The study was reviewed and approved by the Institutional Review Board (IRB) committee of Hanyang University.


## At a glance

- 15 participant(s); 45 SNIRF recording(s); task(s): mentalbci; device (sidecar): OBELAB NIRSIT; sampling 8.13802 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 45 of 45 selected (table files in the release); subjects: 15; total duration: 16.824 h.
- fNIRS recording files found by the census, by format: {'table': 45}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 3, 'pdf': 1, '': 1}. They stay available from the source repository.
- Raw CSV optical columns 2 through 409 converted. NIRS_TASK1/2/3 auxiliary exports and instrument battery/IMU channels omitted.
- Tasks (BIDS task labels): mentalbci.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 18360}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 15 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: signal table without a probe layout: source/detector indices are the table channel numbers.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 780, 850 | Release Rawdata file structure.pdf | laser sources emit 780 and 850nm wavelength | stated |
| Sampling frequency (Hz) | 8.138020833333334 | Raw Time column; inspection g3c-e-fig-deep1 | All raw runs median step 0.12288 seconds; 1/0.12288 = 8.1380208333 Hz | derived-from-data |
| Device | OBELAB NIRSIT | Release Rawdata file structure.pdf | manufacturer of NIRSIT (OBELAB, Seoul, Korea) | stated |
| Channel kinds | 204 channel pairs, alternating 780/850 continuous-wave amplitude | Release Rawdata file structure.pdf and CSV header | total number of measured channels is 204; Wavelength (780 & 850) | stated |
| intensity_unit | a.u. | Release Rawdata file structure.pdf | unit is arbitrary unit but magnitude proportional to signal power | stated |
| Channel layout | 204 channel identifiers; physical source/detector lookup not supplied | Release Rawdata file structure.pdf | 1-68 3cm; 69-120 1.5cm; 121-156 2.12cm; 157-204 3.35cm | stated |

- Flag: Sampling frequency (Hz) not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.

## Known issues

- No physical optode/channel lookup released: S{k}_D{k} are channel identifiers, not physical optode identities; coordinates unavailable.
- Marker to task-condition mapping undocumented; numeric codes kept.
- Raw source values include negative instrument readings and initial zeros; preserved without filtering.
- Signal values are arbitrary instrument units per release PDF. The optional SNIRF dataUnit field is omitted because a.u. is not an SI identifier; no volts or concentration units are claimed and numerical values unchanged.
- Paper/report check, placement.n_sources: the paper states 24 (doi:10.1038/s41598-017-16639-0, Materials and Methods > High-density multi-distance NIRS, paragraph 7); the deposited data show 204. The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 32 (doi:10.1038/s41598-017-16639-0, Materials and Methods > High-density multi-distance NIRS, paragraph 7); the deposited data show 204. The data were kept as released (raw data are the reference).

## Optode positions

- Placeholder vs physical optodes: the source paper (doi:10.1038/s41598-017-16639-0) reports 24 physical sources and 32 physical detectors on the OBELAB NIRSIT system, whereas the released CSV tables contain 204 numbered channels with no hardware channel-to-optode lookup table. Accordingly, optodes.tsv lists 204 channel-number placeholders (S1..S204, D1..D204) with n/a coordinates rather than guessing a physical optode mapping (documented in optodes.json as well).

## Events

- 1395 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Nonzero raw Marker values 1, 2, 3 and 4 are preserved numerically; condition mapping is not documented in the release so no MA/WC/BL labels are guessed. Durations unknown. Paper describes 10-second task periods.

## Known gaps

- Battery, accelerometer and gyroscope columns not converted..

## Quality checks and reproducibility (version 1.0.1)

- Scripts and internal ingestion reports are **not bundled** in this release: there is no `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) directory in this repository, so `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) and `upstream source (10.6084/m9.figshare.5606029.v1, not bundled here) are not distributed here.
- Independently available upstream resources: the original raw CSV tables and `Rawdata file structure.pdf` are available from Figshare (https://doi.org/10.6084/m9.figshare.5606029.v1), and the associated article is available at https://doi.org/10.1038/s41598-017-16639-0.
- Automated signal-integrity and feasibility QC output for this release is bundled in `derivatives/neuralreport/` (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
- Ingestion QC summary (recorded during conversion): unit check OK (raw note: 100% of channels have non-positive samples, 1% a median <= 0, consistent with dark/disconnected channels or a device offset; most channels positive); channel layout CONSISTENT, 0 outlier recordings.

## Paper and verification

- Paper: Jaeyoung Shin (first author) (2017). Performance enhancement of a brain-computer interface using high-density multi-distance NIRS. Scientific Reports. https://doi.org/10.1038/s41598-017-16639-0
- Association with this dataset: confirmed (data statement: figshare record with the article's title and abstract / deposit ReferencesAndLinks https://doi.org/10.6084/m9.figshare.5606029.v1 and doi 10.103 [...]; N: 15 healthy volunteers / deposit 15 sub-* folders, 45 recordings (3 sessions); task: mental arithmetic and word-chain tasks vs baseline (BCI) / deposit TaskName mentalbci; device: NIRSIT (OBELAB), 24 sources, 32 detectors, 204 channels, 8.138 Hz / deposit NIRSIT (OBELAB), 8.138 Hz, 780/850; 204 channel pairs (table export); authors: Shin J, Kwon J, Choi J, Im C (Sci Rep) / deposit Authors: Jaeyoung Shin; Jinuk Kwon; Jong-Kwan Choi; Chang-Hwan Im).
- Verification summary (performed during ingestion; the detailed match logs are not bundled in this release):
- Agrees (6): device.make (OBELAB); device.model (NIRSIT); device.wavelengths_nm (780, 850); device.sampling_rate_hz (8.138); placement.n_channels (204); participants.n (15).
- Filled in from the paper (1): EthicsApprovals = The study was reviewed and approved by the Institutional Review Board (IRB) committee of Hanyang University in dataset_description.json (doi:10.1038/s41598-017-16639-0, Materials and Methods > Participants, paragraph 6).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (7): device.short_separation (yes); placement.sd_distance_mm (15, 21.2, 30, 33.5); placement.regions (prefrontal cortex); participants.age_mean (22.5); participants.age_sd (2.1); participants.age_unit (years); participants.population (adults).
- Disagrees (2): placement.n_sources: deposit 204, paper 24; placement.n_detectors: deposit 204, paper 32. The data were kept; see Known issues.
- Ethics (paper): "The study was reviewed and approved by the Institutional Review Board (IRB) committee of Hanyang University" (doi:10.1038/s41598-017-16639-0, Materials and Methods > Participants, paragraph 6); consent: "each participant signed a written consent prior to their participation in the experiment".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 45 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
