# VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients

Intra-operative BIS-monitor EEG from surgical patients, converted to BIDS-EEG from the VitalDB open dataset (version 1.0.0).

## Overview

VitalDB records vital signs automatically during surgery and anaesthesia at Seoul National University Hospital. This
release contains only the two-channel EEG waveform (frontal EEG as delivered by the BIS monitor) and the case event markers. The EEG is the original 128 Hz signal in microvolts.

## Participants and clinical table

The tree holds 5552 subject directories (`sub-<caseid>`), one per upstream surgical case that carries an EEG waveform,
and `participants.tsv` has 5552 rows. The same patient can appear in more than one case (repeat surgery); the upstream
`subjectid` column in `participants.tsv` marks this. Clinical columns are copied as published upstream, except the
admission and discharge offsets, which are not carried over, and the age published upstream as '>89' (given as n/a with an
`age_over_89` flag).

## What is included

- `sub-*/eeg/*_eeg.bdf`: BIS EEG channels `EEG1_WAV` and `EEG2_WAV` at 128 Hz, stored as 24-bit BDF with a 0.05 uV digital step
  (the upstream values lie on this grid; values are not filtered, resampled or re-referenced).
- `sub-*/eeg/*_events.tsv`: the upstream case event markers (case started, surgery started, surgery finished, case finished).
- `participants.tsv` / `participants.json`: upstream clinical table.

## What was left out

All other upstream tracks, including the BIS-derived numeric tracks (BIS index, SQI, EMG power, SR, SEF, total power) and the arterial, ECG, plethysmography, ventilator, anaesthesia machine and infusion devices, cerebral oximetry
tracks, the laboratory table, and the upstream cases that cannot be converted losslessly and the recordings in which both channels are constant over the whole file. Of the 6388 upstream cases, 5552 are included and 836 are not: 822 have no BIS EEG waveform in the released file, 7 have EEG
channel 1 and channel 2 packets that do not line up in time, 5 have samples that do not lie on the 0.05 uV grid, and
2 have amplitudes beyond the range of the BDF encoding used here. In addition, 8 recording(s) (4.91 h) in which both channels are constant over the whole file were left out. Upstream absolute timestamps are not carried (upstream
had already shifted them). Admission and discharge offsets were not carried over.

## Conversion

Upstream `.vital` files were read with a small custom reader and the EEG samples written unchanged. A new recording (`run-NN`)
starts wherever the upstream EEG track has a time gap longer than 1 s or contains missing (NaN) samples; those samples are
dropped, not filled, and runs shorter than 1 s are dropped. 2355 subject(s) have more than one run; 8892 recordings in total.
Gaps shorter than 1 s between packets are treated as clock jitter and not marked. Non-finite samples are treated like missing
samples.

## Recording hours

Measured from the converted files: 18036.4 hours of EEG (8892 recordings). This is the length of the EEG track, not the
duration of each case (the summed upstream case durations of the included cases are 18260.7 hours).

## Licence and ethics

Licence CC-BY-4.0, as stated on the upstream PhysioNet page. Ethics statement and approval number are quoted from the upstream
record in `dataset_description.json`. The upstream VitalDB data-use text additionally asks users not to attempt to identify any person from the data.


## Citation and contact

Hyung-Chul Lee, Chul-Woo Jung. "VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients". https://physionet.org/content/vitaldb/1.0.0/. This deposit is a signal-identical BIDS conversion of that release.

## Source

Lee, H.-C., Jung, C.-W. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients (version 1.0.0).
PhysioNet. https://doi.org/10.13026/czw8-9p62. Paper: https://doi.org/10.1038/s41597-022-01411-5

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The acquisition and free disclosure of the data was approved by the Institutional Review Board of Seoul National University Hospital (H-1408-101-605). The study was also registered at clinicaltrials.gov (NCT02914444). Written informed consent was waived due to anonymity of the data. Data collection was performed in accordance with relevant guidelines and regulations of the institutional Ethics Committee. (PhysioNet project page, Ethics section).

## At a glance

- 5552 participant(s); 8892 EEG recording(s); task(s): surgery; device (sidecar): Covidien BIS Vista; sampling 128 Hz (conversion is signal-identical; details in Conversion above).
