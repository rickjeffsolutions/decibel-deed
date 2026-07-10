# Evidence Package Format Specification
## DecibelDeed — Administrative Hearing Submission Standard

**Version:** 2.4.1
**Status:** DRAFT (pending sign-off from Priya and whoever handles the Sacramento pilot)
**Last revised:** 2026-06-28
**Maintainer:** core team / ask Tariq if something's broken

---

<!-- TODO: check if this still matches what Oakland sent back in April. i think they changed the exhibit numbering requirement again. JIRA-3341 -->

## 1. Overview

This document defines the canonical structure of a **DecibelDeed Evidence Package (DDEP)** — the artifact submitted to administrative hearing boards when a noise violation citation is contested. The goal is a format that is simultaneously machine-generated, legally defensible, and readable by a municipal clerk who has never heard of JSON.

Supported jurisdictions as of v2.4: Oakland CA, Denver CO, Portland OR, Austin TX, Nashville TN, and Pittsburgh PA (Pittsburgh is weird, see Section 7).

<!-- nota bene: Chicago said they'd be ready Q1. it is Q2. nada. don't promise Chicago to anyone. -->

---

## 2. Package Structure

A DDEP is a **signed ZIP archive** with the `.ddep` extension. Internal layout:

```
{citation_id}/
├── manifest.json
├── metadata.json
├── audio/
│   ├── raw_{timestamp}.flac
│   ├── calibrated_{timestamp}.flac
│   └── waveform_thumb.png
├── measurements/
│   ├── readings.csv
│   ├── statistical_summary.json
│   └── calibration_cert.pdf
├── chain_of_custody.json
├── device_attestation.json
└── exhibits/
    ├── EX-01_location_map.pdf
    ├── EX-02_decibel_chart.pdf
    └── EX-03_ordinance_reference.pdf
```

<!-- the waveform_thumb.png is optional technically but Denver won't accept without it. add a validation warning if missing, not an error. Marcus disagrees, Marcus is wrong -->

---

## 3. manifest.json

Required fields:

| Field | Type | Notes |
|-------|------|-------|
| `ddep_version` | string | semver, must match supported range |
| `citation_id` | string | UUID v4 |
| `jurisdiction_code` | string | ISO 3166-2 subcode, e.g. `US-CA` |
| `municipality_id` | string | internal DD municipality code |
| `created_at` | string | ISO 8601, UTC |
| `package_hash` | string | SHA-256 of all other files concatenated |
| `signature` | string | base64 Ed25519 sig over package_hash |

The `package_hash` is computed **before** `manifest.json` is written. If you're confused about the order of operations here, yes, so was I. See `pkg/signer/build_sequence.go`.

<!-- TODO: add `submitter_id` field — blocked since the auth refactor in March. CR-2291 -->

---

## 4. Audio Evidence Requirements

### 4.1 Raw Recording

- Format: FLAC, lossless only. No MP3. No AAC. No excuses.
- Sample rate: ≥ 44100 Hz
- Bit depth: 24-bit minimum
- Duration: Full capture window, minimum 30 seconds of violation-period audio
- Metadata: Embedded GPS coords, device ID, firmware version

### 4.2 Calibrated Recording

The `calibrated_*` file is the raw recording after applying the device calibration offset. This is what hearing boards actually look at.

Calibration must reference a cert issued within **90 days** of the recording. Older certs invalidate the package in all supported jurisdictions except Pittsburgh (Pittsburgh accepts 180 days because of course they do, §7).

<!-- honestly why do we even support Pittsburgh. the municipal code is a nightmare. Delphine spent a whole week on it -->

### 4.3 Prohibited Processing

The following transforms **invalidate** the evidence chain and must never be applied to either audio file:

- Noise reduction / suppression filters
- Loudness normalization (LUFS targeting)
- Dynamic range compression
- Any editing whatsoever — trimming, splicing, fading

---

## 5. Measurement Data

### 5.1 readings.csv

Tab-separated (yes, tabs, don't ask). Required columns:

```
timestamp_utc	dB_SPL_A	dB_SPL_C	dB_SPL_Z	peak_dB	measurement_interval_ms
```

- `dB_SPL_A` is A-weighted. This is what the ordinance usually references.
- `dB_SPL_C` required for low-frequency / bass violation cases
- `dB_SPL_Z` = flat weighting, unweighted. Include it even if the ordinance doesn't reference it.
- Measurement interval must be consistent within a file. 125ms is our default.

Minimum row count: 240 (= 30 seconds at 125ms). More is better. Way more is fine.

### 5.2 statistical_summary.json

```json
{
  "leq_A": 73.4,
  "leq_C": 76.1,
  "l10": 77.2,
  "l50": 71.8,
  "l90": 64.3,
  "peak_dB": 89.1,
  "violation_threshold_dB": 65,
  "violation_threshold_source": "Oakland MC §8.18.010(b)(3)",
  "exceedance_dB": 8.4,
  "exceedance_duration_seconds": 184,
  "measurement_period_start": "2026-04-11T02:17:04Z",
  "measurement_period_end": "2026-04-11T02:22:56Z"
}
```

<!-- the L10/L50/L90 stuff was Tariq's idea and tbh it's grown on me. hearing officers actually look at the percentile spread. helps when the violator claims it was "just a brief spike" -->

`exceedance_dB` = `leq_A` minus `violation_threshold_dB`. If negative, you don't have a case. The app shouldn't let you generate a package in that case but добавьте валидацию на сервере тоже.

---

## 6. Chain of Custody

`chain_of_custody.json` must document every state transition the recording touched. Each entry:

```json
{
  "event": "CAPTURE_START",
  "timestamp": "2026-04-11T02:17:04Z",
  "actor": "device:DD-SN-00847231",
  "location": {"lat": 37.8044, "lon": -122.2711},
  "notes": ""
}
```

Valid event types (in typical order):

1. `CAPTURE_START`
2. `CAPTURE_END`
3. `CALIBRATION_APPLIED`
4. `PACKAGE_CREATED`
5. `PACKAGE_SIGNED`
6. `SUBMITTED_TO_JURISDICTION`

Any gap or out-of-order event MUST cause a validation failure. Hard stop.

---

## 7. Jurisdiction-Specific Overrides

<!-- this section is already a disaster and we've only launched in 6 cities. good luck future me -->

### 7.1 Pittsburgh, PA

Pittsburgh uses Allegheny County's modified Noise Control ordinance. Specific differences:

- Calibration cert validity: **180 days** (not 90)
- Exhibit numbering: Roman numerals preferred (EX-I, EX-II...). We generate both and let them pick which they want at export. Dumb but that's what they asked for.
- `dB_SPL_C` column technically optional but their hearing board likes it — include it anyway
- Requires a separate **Notarial Attestation** page if citation amount exceeds $500. Template in `assets/templates/notarial_pgh.docx`.

### 7.2 Nashville, TN

Live music entertainment district carve-outs apply. Do not flag violations from venues holding an active Entertainment District License unless the dB level exceeds **85 dB(A)** (not the standard 65). License lookup hits `nashville_lic_api` — if the API is down, fail open with a visible warning stamped on the package. Priya will hate this decision. We talked about it.

### 7.3 Austin, TX

<!-- TODO: Austin added a QR code requirement in May. JIRA-3408. not done yet. packages for Austin still export but missing QR, which technically makes them non-compliant. not great -->

Requires a QR code on EX-02 linking to the online dossier. Implementation pending — see JIRA-3408.

---

## 8. Signature and Verification

All packages are signed with the DD platform signing key (Ed25519). Public key is published at:

`https://api.decibeldeed.com/.well-known/signing-key.pub`

Jurisdictions can verify package integrity independently using any standard Ed25519 tool. We should probably write a standalone verifier CLI for municipal IT departments. That's a someday thing.

Key rotation happens every 12 months. Previous key stays valid for verification for 24 months after rotation. Current key ID: `dd-signing-2025-v1`.

---

## 9. Validation Rules Summary

Packages that fail any of the following are **rejected at submission time**:

- [ ] DDEP version unsupported for target jurisdiction
- [ ] Package hash mismatch
- [ ] Signature invalid or missing
- [ ] Audio files not FLAC
- [ ] Calibration cert expired per jurisdiction rules
- [ ] Chain of custody events out of order
- [ ] `leq_A` does not exceed `violation_threshold_dB`
- [ ] Fewer than 240 measurement rows
- [ ] Missing required exhibits

Packages that fail the following generate a **warning** (submission allowed):

- [ ] `waveform_thumb.png` missing (except Denver — Denver makes it an error, handled via jurisdiction config)
- [ ] `dB_SPL_C` column missing (except Pittsburgh — see §7.1)
- [ ] Exhibit files exceed 5MB each

---

## 10. Open Questions / Blockers

- How does Sacramento want the ordinance reference formatted? They replied once and then went quiet. (#441)
- Do we need to notarize packages in TX or just Pittsburgh? Delphine is looking into it.
- The `submitted_at` timestamp — should it come from our server or the jurisdiction's ack? Currently using ours which feels sketchy for legal purposes.
- Version deprecation: when do we sunset v2.2 packages? Some old citations are still contested on v2.2. Ask Tariq.

<!-- 2am. going to bed. someone review this before the Denver pilot meeting thursday -->

---

*Internal use only. Not for distribution to respondents or opposing counsel.*