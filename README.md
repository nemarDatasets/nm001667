[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001667-blue)](https://doi.org/10.82901/nemar.nm001667)

# Replication Data for: "The effect of stimulus saliency on the modulation of ongoing neural oscillations related to thermonociception: a Registered Report"

Raw EEG thermonociception recordings converted from the complete set of deposited BDF recordings.

## Scope

Dataverse release 1.0 contains 33 original BDF EEG recordings, and all 33 were converted to BrainVision BIDS. The release also contains MATLAB session and analysis files, Letswave analysis files, scripts, tabular outputs, and a workbook; those non-recording files (analysis, script, workbook and MATLAB/Letswave files) were not converted and are available from the source release. No source BDF recording was omitted.

The linked article reports 35 recruited adults, 33 participants with behavioral data used in analysis, and 31 participants with EEG data used in analysis. The source release deposits 33 distinct BDF recording files. This conversion represents the 33 deposited recording identities and does not infer which recordings were excluded from the article's EEG analysis.

## BIDS labels and conversion

The `task-thermonociception` label comes from the source record and linked paper's thermonociceptive stimulation paradigm. Each source BDF subject number maps directly to one BIDS subject label; no cross-session or cross-study identity linkage was inferred. BDF signals and annotations were read with MNE and written as BrainVision by MNE-BIDS. Measurement dates were omitted. Sampling frequencies, channel names and physical calibration come from each source BDF header. The recordings were acquired with a 64-channel BioSemi ActiveTwo system (50 Hz mains) according to the linked article.

## Events

Every trial is marked in the source Status channel with the same trigger value for both conditions. For 21 of the 33 recordings the Status channel holds exactly the initial status value plus 24 trial triggers, and `trial_type` for those 24 triggers is `highOddball` or `lowOddball`, taken in presentation order from the `trial_order` variable of the participant's MATLAB session file in the source release (the source's own `assign_event_names_EEG.m` uses the same variable to label trials). For the other 12 recordings the number of Status transitions does not match the 24 scheduled trials, so no condition labels were assigned and the raw Status code (prefixed `code`) is kept; its meaning is not documented upstream.

## Participants

`participants.tsv` lists handedness only for the two participants the source workbook marks as left-handed (sub-s15, sub-s17); age, sex and handedness of the others are not stated per participant in the source release (`n/a`).

## Ethics

The linked article states exactly: “The local Research Ethics Committee approved all experimental procedures (Commission d’Ethique hospitalo-facultaire, Saint-Luc Hospital & UCLouvain, B403201316436).”

## Source and licence

Source: Dataverse release 1.0, https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/542CLY&version=1.0 (DOI 10.7910/DVN/542CLY). The source release is CC0 1.0.
