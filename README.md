# Acoustic and Vibroacoustic Information Security Assessment

A documentation-focused cybersecurity case study based on an academic laboratory exercise about protecting speech information from direct acoustic, structure-borne vibration, and low-frequency acoustic-to-electrical leakage paths.

## Project overview

The exercise reviews how speech information may travel beyond a protected space through:

- **Direct acoustic transmission** through openings and building components.
- **Vibroacoustic transmission** through mechanically coupled structures.
- **Low-frequency acoustic-to-electrical conversion (AEP)** in auxiliary technical equipment and connected lines.

The work demonstrates a defensive assessment workflow: identify possible paths, interpret controlled measurement results, calculate signal-to-noise indicators and line attenuation, compare speech-intelligibility estimates with stated criteria, and document mitigations.

## Assessment approach

1. Define the protected information and the general assessment boundary.
2. Identify possible airborne acoustic and structure-borne paths.
3. Review the measurement method and the role of acoustic and vibration sensors.
4. Review the low-frequency AEP method for auxiliary connected equipment.
5. Check calculations, normalization, attenuation, and threshold comparisons.
6. Record limitations and recommend proportionate defensive improvements.

The methodology is described in [`docs/methodology.md`](docs/methodology.md).

## Source review and calculation quality

A review of the submitted academic report found several editorial and calculation issues. In particular, the first protocol's variant and measurement-location labels do not match its underlying source dataset, the vibration-channel intelligibility result cannot be reproduced from the printed table using the guide's formula, and one AEP input value is transcribed incorrectly. The detailed findings are documented in [`docs/calculation-review.md`](docs/calculation-review.md) and [`docs/source-review.md`](docs/source-review.md).

For this reason, the repository does **not** present the vibration-channel compliance claim as verified. It distinguishes reported findings from calculations that could be checked against the supplied method guide.

## Defensive considerations

Potential measures discussed at a general level include improving acoustic isolation at doors and other building interfaces, reducing unintended mechanical coupling, reviewing auxiliary devices and their connected lines, applying approved line-protection measures where required, and maintaining controlled access and operational procedures.

## Privacy and publication scope

This public case study intentionally excludes the original report and method-guide files, names, signatures, institutional and room identifiers, addresses, floor plans, room diagrams, equipment inventories, serial numbers, wiring layouts, and raw measurement tables. These details are not needed to explain the assessment process and should not be published as part of a public portfolio.

## Limitations

- This is an academic case study, not a real-world certification or formal security attestation.
- No physical measurements were repeated for this repository.
- Instrument calibration, test conditions, and the original measurement environment were not independently verified.
- Some source calculations remain unresolved and are explicitly identified as such.
- No offensive interception instructions, scripts, or operational procedures are included.

## Repository structure

```text
.
├── README.md
├── .gitignore
└── docs/
    ├── methodology.md
    ├── calculation-review.md
    └── source-review.md
```
