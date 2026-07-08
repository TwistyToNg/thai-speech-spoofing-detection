# Thai Speech Spoofing Detection

Research project on detecting replayed or synthesized Thai speech for voice-authentication security.

The work studies whether audio features can distinguish genuine Thai speech from spoofed samples, including replay-style attacks and synthesized voice. The project was developed as an academic independent study and is presented here as a research portfolio artifact.

## Problem

Voice authentication can fail when an attacker replays a recording or generates synthetic speech. Thai adds an additional challenge because tonal patterns and pronunciation features can influence the way audio models separate genuine and spoofed samples.

## Approach

- Extract speech features with audio analysis tooling.
- Compare genuine and spoofed speech patterns.
- Train classification models for spoof detection.
- Evaluate detection performance using accuracy and equal error rate concepts.
- Document the research process through notebooks, reports, and presentation materials.

## Repository Structure

- `docs/` - research report and presentation assets
- `notebooks/` - preprocessing, feature extraction, modeling, and evaluation notebooks
- `_archive/` - archived working materials

## Tech Stack

- Python
- Librosa
- TensorFlow / Keras
- PyCaret
- pandas / NumPy
- Matplotlib / Seaborn

## Results Summary

The project reports strong performance in controlled research conditions, including high classification accuracy and low equal error rate. Treat these results as academic experiments rather than a production biometric-security claim.

## How To Review

1. Start with the report and slides in `docs/`.
2. Review notebooks in `notebooks/` to understand preprocessing, feature extraction, and model evaluation.
3. Check assumptions and dataset constraints before comparing the reported metrics to production voice-authentication systems.

## Limitations

- The repository is research-oriented, not production-ready.
- Dataset details and access may be limited by academic or privacy constraints.
- Real-world spoofing robustness would require broader attack types, recording devices, channels, and background-noise conditions.
