# sia3-discovery-cost-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The measured price of a sparse discovery: how many evaluations for the second of three.

| | |
|---|---|
| OMEGA seal | OMEGA-000001009 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T10:34:14Z |
| Merkle root | `1ed62669954b659a75d08586ab8f159f85e31a7432895792824d1a8ae78f78f1` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DISCOVERY_COST_CURVE_MEASURED** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/sia3-discovery-cost-2026-11-30/`.

## Contents

- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SIA3_ENGINE_FREEZE.json`
- `SIA3_PREREGISTRATION.json`
- `SIA3_ROWS.json`
- `SIA3_RUN_REPORT.json`
- `VERIFICATION_RESULTS.json`
- `verify_sia3_offline.py`
