# Moonshot — EAD/DAD model

Experimental evidence and a modeling handoff for comparing EAD-like and DAD-like events in neuronal plateau potentials. Waveform labels and evidence for mechanism remain separate.

## Start here

1. Download **EAD_DAD_model_transfer_20261129.zip** from the [2026-11-29 handoff release](https://github.com/leeovaasjo/EAD_DAD_model/releases/tag/handoff-2026-11-29).
2. Extract the ZIP and read `00_START_HERE.txt` and `01_DEFINITIONS_AND_FINDINGS.txt`.
3. Send [MODEL_DETAILS_REQUEST.txt](MODEL_DETAILS_REQUEST.txt) to the assistant on the computer running the NEURON model, together with the package. It requests the actual compartments, calcium pools, channel equations, fitted recording IDs, model source, and reproducible simulations.

## Experimental package

- 33 original ABF recordings from 33 neurons and 40 full-sweep CSV/NPZ exports.
- 28-event pilot and 23-item landmark review queue, including timing exceptions, uncertain cases and Unclassifiable annotations.
- EAD/DAD analyses, trace examples, shelf and TEV/TRP figures, and two historical PDF reports.
- Human intrinsic properties, AP/PPT thresholds, TRP-like voltage-tail measurements, morphology metrics and corrected-scale anatomy figures.
- Exact Quick Analyzer measurement code, portable runner, source provenance and SHA256 integrity checks.

The ZIP is attached as a release asset. GitHub's automatically generated source-code ZIP contains only this repository's documents, not the full experimental package.

## Annotation provenance

The latest usable review source recovered for this package is the **November 20, 2026 project backup**. Reviews made after that backup are not certified. Older reports preserve their earlier labels and provisional landmarks. The package includes a change audit: ED12 and ED16 became Borderline; ED24 became untyped ADP; one reviewed sweep became Unclassifiable. Do not turn historical group statistics into a validated classifier. See [ANNOTATION_SOURCE_STATUS.json](ANNOTATION_SOURCE_STATUS.json) and [DEFINITIONS_AND_FINDINGS.txt](DEFINITIONS_AND_FINDINGS.txt).

The remote NEURON model source is **not included yet**. This repository begins with the experimental handoff and the request needed to document that model.

## Integrity

Package: `EAD_DAD_model_transfer_20261129.zip` (51,559,610 bytes).

SHA256: `4ec4b21017b6400ae9da0ab202f27899ca9bc8ef7c9cdbaf613e8be530ebdd5e`

After extraction, run `python 10_validation/verify_package.py` to verify all packaged files. NumPy is sufficient for the standalone measurement runner; pyABF is optional for opening the original ABF files.

This is a private research repository. No license or public data-release permission is granted by this upload.
