[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001361-blue)](https://doi.org/10.82901/nemar.nm001361)

# Jeong2020 — Multimodal EEG for 11 intuitive movement tasks (resampled 1000 Hz, part 4/5: sub16-sub20)

## What this dataset is

BIDS (raw) EEG dataset: Jeong2020 — Multimodal EEG for 11 intuitive movement tasks (resampled 1000 Hz, part 4/5: sub16-sub20). This deposit contains 5 participant(s); 3 session label(s); 87 EEG recording(s); task(s): multigraspmi, multigrasprealmove, reachingmi, reachingrealmove, twistmi, twistrealmove. Source record: https://doi.org/10.5281/zenodo.19021430.
Part 4 of 5: sub16, sub17, sub18, sub19, sub20. Repackaged EEG data from Jeong et al. (2020), originally hosted on GigaDB (DOI: 10.5524/100788). Raw BrainVision recordings resampled from 2500 Hz to 1000 Hz for practical download sizes. All channels preserved (EEG + EMG + EOG). 25 subjects total (split across 5 Zenodo records), 3 sessions each, 3 tasks (reaching, multigrasp, twist) x 2 conditions (MI, realMove) = up to 18 recordings per subject per session. 71 channels, 1000 Hz, BrainVision format (.vhdr/.vmrk/.eeg). Paper: Jeong, J. H. et al. (2020). Multimodal signal dataset for 11 intuitive movement tasks from single upper extremity during multiple recording sessions. GigaScience, 9(10), giaa098. DOI: 10.1093/gigascience/giaa098

This BIDS dataset contains 87 recordings (87 BrainVision) from 5 subject labels, 53.8 h of data in total (measured from the file headers).


## Citation and contact

Jeong, Jeong-Hyun, Cho, Jeong-Hyun, Shim, Kyung-Hwan, Kwon, Byoung-Hee, Lee, Byeong-Hoo, Lee, Do-Yeun, Lee, Dae-Hyeok, Lee, Seong-Whan. "Jeong2020 — Multimodal EEG for 11 intuitive movement tasks (resampled 1000 Hz, part 4/5: sub16-sub20)". https://doi.org/10.5281/zenodo.19021430. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Jeong2020 — Multimodal EEG for 11 intuitive movement tasks (resampled 1000 Hz, part 4/5: sub16-sub20), https://doi.org/10.5281/zenodo.19021435 (CC-BY-4.0), retrieved 2026-12-07.
Associated publication: https://doi.org/10.1093/gigascience/giaa098
Participant count: the upstream record text mentions 25 participants (counts as the authors wrote them, possibly per group, experiment or analysis), while the upstream file and folder names carry 5 distinct subject labels. The labels are used as-is; no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in BrainVision format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 87 of the 87 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 5 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-07)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: All the experimental protocols and environments were reviewed and approved by the Institutional Review Board (IRB) at Korea University (1040548-KU-IRB-17-181-A-2). Ethical Approval This study was reviewed and approved by the Institutional Review Board at Korea University (1040548-KU-IRB-17-181-A-2).

## At a glance

- 5 participant(s); 3 session(s); 87 EEG recording(s); task(s): multigraspmi, multigrasprealmove, reachingmi, reachingrealmove, twistmi, twistrealmove; device (sidecar): Brain Products; sampling 1000.0 Hz (conversion is signal-identical; details in Conversion above).
