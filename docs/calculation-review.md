# Calculation Review

This note records checks performed by comparing the submitted report with the supplied laboratory guide. It is not a replacement measurement protocol and does not certify the underlying environment.

## 1. Direct acoustic and vibroacoustic protocol

### Variant and measurement-location labels

The report cover and the body of the first protocol identify Variant 1, but the protocol heading and results heading identify Variant 5. The acoustic and vibration input tables, however, match the guide's Variant 1 dataset for a single door. The guide labels Variant 5 as a ventilation-duct / heating-system case. The first protocol should therefore be consistently labeled Variant 1, and its result captions should identify the door measurements rather than the ventilation duct or heating system.

### Direct acoustic result

The reported direct-acoustic speech-intelligibility result is consistent with the signal-to-noise values shown in the report and the calculation method in the guide. It exceeds the stricter criterion for concealing conversation content, while remaining below the less stringent criterion for preventing unintended listening. The comparison sign in the report's sentence for the latter criterion is incorrect: it should express a value less than or equal to that criterion.

### Vibroacoustic result — not verified

The vibration table contains internal arithmetic inconsistencies:

- The first signal-to-noise entry is shown with a negative sign, although the displayed normalized signal level minus the displayed background level is positive.
- One normalized vibration-signal entry has transposed digits; subtracting the displayed normalization adjustment from the displayed signal level yields a different value.
- Reapplying the speech-intelligibility formula from the guide to the values in the report does not reproduce the reported vibroacoustic intelligibility result. The recalculated result is above the stated stricter threshold, not below it.

Consequently, the report's conclusion that the vibroacoustic channel meets the criterion is not supported by the printed intermediate values. The vibration calculations must be rebuilt from the authoritative measurement inputs before a compliance conclusion is used.

## 2. Low-frequency AEP protocol

### Input transcription

The final frequency row in the report's signal-plus-noise input column contains a transposed value. The laboratory guide lists the intended source value, and the report's subsequent voltage conversion is consistent with that intended value rather than the value printed in the input table. The input cell should be corrected in the academic report before it is treated as a clean record.

### Intermediate checks

The derived informative-signal voltage values are consistent with subtracting the noise power from the signal-plus-noise power. The reported line attenuation coefficients also agree with the ratio of the two line-voltage measurements, and the boundary signal-to-noise values are consistent with applying the reported attenuation coefficients.

The speech-intelligibility figures in this second protocol are retained as source-reported results only; they were not independently reproduced from a complete calculation workbook. They should not be represented as independently validated by this repository.

## 3. Overall assessment of calculation quality

| Area | Review outcome |
|---|---|
| Variant / test-object labels | Inconsistent; source comparison supports Variant 1 door data |
| Direct acoustic calculation | Reproduces the reported value; one threshold-comparison sign needs correction |
| Vibroacoustic calculation | Does not reproduce the reported intelligibility result; compliance claim not supported |
| AEP input table | One transposed source value |
| AEP line attenuation | Intermediate ratios are internally consistent |
| AEP intelligibility outputs | Source-reported; not independently reproduced |

## 4. Publication rule

This repository therefore describes the assessment methodology and the quality-review findings. It does not publish raw measurement tables or claim that all three paths were demonstrated to comply with the required criteria.


## 5. Document-quality issues

The submitted report also needs editorial cleanup before academic resubmission. The first protocol repeats a description paragraph and uses inconsistent captions. The last page has a table-border/layout artifact that runs into the conclusion text, duplicated threshold notation, and stray characters. These presentation defects do not change the calculation review, but they make the report look unfinished.
