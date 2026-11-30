[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001008-blue)](https://doi.org/10.82901/nemar.nm001008)

# Long-COVID-fNIRS Data Processing and Model Analysis

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the averaged haemodynamic response (HRF columns of the authors' `patient_<n>_data.tsv`, starting 2 s before stimulus onset) of one participant for one condition.

The Zenodo record says: "The data were preprocessed to remove noise and artifacts, and then statistical features were extracted from the fNIRS time series data." The upstream folder is named `Long_COVID_fNIRS_Raw_Data`, but its TSV files hold HRF (averaged response) columns, not continuous recordings.

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 17 participants, 34 files. Task labels (files): nirs (34).
- Each file is one averaged response of 27.04 s sampled at 25 Hz: HbO, HbR and HbT concentration changes per source-detector channel (channels.tsv labels the unit M, mol/L; the source export does not state a unit and values are of order 1e-6).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://zenodo.org/doi/10.5281/zenodo.13358021 (doi:10.5281/zenodo.13358021), licence CC-BY-4.0.
- Record creators: Morales-Cervantes, Antony; Herrera, Victor; Zamora-Mendoza, Blanca Nohemí; Flores-Ramírez, Rogelio; Guevara, Edgar.

## Ethics
Ethics statement The studies were conducted on human participants who signed informed consent according to the Declaration of Helsinki (with registration number 77-21) at the Neurology Department of the Central Hospital "Dr. Ignacio Morones Prieto" in Mexico from October 2021 to October 2022. (description of the upstream Zenodo record, doi:10.5281/zenodo.13358021)
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 34 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
