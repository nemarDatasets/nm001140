[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001140-blue)](https://doi.org/10.82901/nemar.nm001140)

# VitalDB: intra-operative BIS EEG subset in surgical patients

**Scope of this NEMAR deposit:** this dataset contains the intra-operative two-channel BIS EEG subset (`BIS/EEG1_WAV` and `BIS/EEG2_WAV`, 128 Hz, 8,892 BDF recordings across 5,552 surgical cases of 5,331 patients, 18,036.39 h) converted to BIDS-EEG from VitalDB version 1.0.0 on PhysioNet (original source title: *"VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients"*, version 1.0.0, https://doi.org/10.13026/czw8-9p62, CC-BY-4.0). It is not the full multi-parameter VitalDB database: only the two BIS EEG waveform tracks, the case event markers (`*_events.tsv`), and the perioperative clinical tables (`participants.tsv` and per-case `sub-*/sub-*_sessions.tsv` / `sessions.json`) are included; all other 194 VitalDB device and numeric tracks, `lab_data.csv`, and the original `.vital` files are omitted (see "Files" and "What was left out").

## What VitalDB is

VitalDB is an open dataset from Seoul National University Hospital, Seoul, Korea (Lee et al., 2022, Scientific Data
9:279, doi:10.1038/s41597-022-01411-5). It holds 6388 surgical cases of 6090
patients who had non-cardiac (general, thoracic, urological or gynaecological) surgery under general anaesthesia, spinal
anaesthesia or sedation/analgesia at Seoul National University Hospital. During each case the Vital Recorder program
stored the signals of the monitoring devices in use (196 parameters in total, 16 to 129 per case) in one `.vital` case
file; perioperative patient information was taken from the hospital's electronic medical records. The brain monitor was
a BIS Vista ("BIS Vista TM, Medtronic, Dublin, Ireland" in the record; BIS 4.1 engine per the paper's device table),
which delivers two EEG waveform
tracks, `BIS/EEG1_WAV` and `BIS/EEG2_WAV` ("EEG wave from channel 1"
and "... channel 2", 128 Hz, microvolts, upstream `track_names.csv`).

## Subjects, sessions and runs

- `sub-<label>`: one patient. The label is the upstream `subjectid` ("Deidentified hospital ID of patient", 1-6090),
  zero-padded to 4 digits.
- `ses-case<label>`: one surgical case of that patient. The label is the upstream `caseid` (assigned at random upstream,
  1-6388), zero-padded to 4 digits. A patient who was operated on more than once has one session per included case.
- `task-surgery`: the continuous recording of the case during surgery and anaesthesia (VitalDB has no experimental task).
- `run-NN`: one gap-free segment of the case's EEG track, numbered in time order within the case (see "Conversion").

The tree holds 5331 patients (`participants.tsv`, 5331 rows) and 5552 sessions (one per included case). 181 patients have
more than one included case (161 have 2, 13 have 3, 3 have 4, 1 has 5, 2 have 6 and 1 has 12). Upstream VitalDB states
6388 cases of 6090 patients; this dataset has fewer because only cases with a convertible BIS EEG waveform were converted:
759 upstream patients have no such case.

## Files

- `sub-*/ses-*/eeg/*_eeg.bdf`: channels `EEG1_WAV` and `EEG2_WAV`, 128 Hz, 24-bit BDF with a 0.05 uV digital step. The
  upstream sample values lie on this grid (to within float32 rounding, below 0.001 uV) and were written unchanged (no
  filtering, resampling or re-referencing).
- `sub-*/ses-*/eeg/*_events.tsv`: the upstream case event markers ("Case started", "Surgery started", "Surgery finished",
  "Case finished"). Each marker is in the events file of the run during which it occurred, or of the nearest run, with
  its onset in seconds from the first sample of that run (negative: before it).
- `sub-*/ses-*/*_scans.tsv`: duration of each run and its start (`onset_in_case`) in seconds after the first converted
  EEG sample of the case, on the upstream relative clock (in the 4 cases whose first segment was left out as flat, see
  "What was left out", no remaining run starts at 0).
- `participants.tsv`: per patient, `sex` (identical across a patient's cases) and `n_cases` (sessions in this dataset).
- `sub-*/sub-*_sessions.tsv`: per case, the other columns of the upstream `clinical_data.csv` as published (case end,
  anaesthesia and operation start/end offsets, age, height, weight, ASA class, department, diagnosis, operation,
  preoperative laboratory values, intra-operative fluids and drugs, outcomes). The upstream age '>89' is given as n/a with
  `age_over_89` = 1. `subjectid` and `caseid` are the subject and session labels. The admission and discharge offsets
  (`adm`, `dis`) and `casestart` (always 0) were not carried over. Column descriptions are in `sessions.json`.

## What was left out

- Every other upstream track: the BIS numeric tracks (BIS index, SQI, EMG power, suppression ratio, spectral edge
  frequency, total power) and all tracks of the other devices (patient monitor, ECG, arterial and plethysmography
  waveforms, anaesthesia machine and ventilator, infusion pumps, cardiac output monitors, cerebral oximeter, rapid infusion
  system). The BIS numeric tracks were first converted to compressed physio tables and then removed, because NEMAR's
  identifier screen cannot read `.tsv.gz` files.
- The upstream laboratory table (`lab_data.csv`) and the original `.vital` files.
- 836 of the 6388 upstream cases: 822 have no BIS EEG waveform track in the released case file (the paper's Table 1 lists
  the BIS Vista in 5566 cases), 7 have channel 1 and channel 2 packets that do not line up in time, 5 have samples that do
  not lie on the 0.05 uV grid, and 2 have amplitudes beyond the range of the BDF encoding used here.
- 8 recordings (4.91 h) in 4 included cases in which both channels are constant over the whole file. Their run numbers
  were not reused, so these 4 cases have gaps in their run numbers, and 7 event markers that were attached to them are
  not in the tree.

## Conversion

The upstream `.vital` files were read with a small custom reader and the EEG samples written unchanged. A new run starts
wherever the upstream EEG track has a time gap longer than 1 s or contains missing (NaN) or non-finite samples; those
samples are dropped, not filled, and segments shorter than 1 s are dropped. Gaps shorter than 1 s between packets are
treated as clock jitter and not marked. 2352 of the 5552 cases have more than one run; there are 8892 recordings in total.
Upstream shifted all times so that each case file starts at 0. In the BDF headers the patient field is "X X X X" and the
recording field "Startdate X X X X" (the EDF+ placeholders for unknown values), and the start date and time are fixed at
01.01.85 00.00.00.

## Recording hours

18036.39 hours of EEG in 8892 recordings, summed from the BDF headers (number of data records times record duration). This
is the length of the EEG track, not the length of the cases (the upstream case durations of the included cases sum to
18260.7 hours).

## Licence, ethics and use

Licence: CC BY 4.0 (Creative Commons Attribution 4.0 International), as stated on the PhysioNet page of VitalDB 1.0.0,
the copy this deposit was converted from (open access). The provider's own website (vitaldb.net) offers its copy under
separate terms that additionally ask users not to attempt to identify any person from the data; please respect that too.

Ethics, quoted from the PhysioNet record and in `EthicsApprovals` of `dataset_description.json`: "The acquisition and free
disclosure of the data was approved by the Institutional Review Board of Seoul National University Hospital
(H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). Written informed consent was waived
due to anonymity of the data. Data collection was performed in accordance with relevant guidelines and regulations of the
institutional Ethics Committee."

## Source and citation

Lee, H.-C., Jung, C.-W. (2022). VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients
(version 1.0.0). PhysioNet. https://doi.org/10.13026/czw8-9p62

Lee, H.-C., Park, Y., Yoon, S. B., Yang, S. M., Park, D., Jung, C.-W. (2022). VitalDB, a high-fidelity multi-parameter
vital signs database in surgical patients. Scientific Data 9, 279. https://doi.org/10.1038/s41597-022-01411-5
