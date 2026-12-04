# e285-dedup-cross-audit-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000240 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T14:55:18Z |
| Merkle root | `0bf81a4a63ee42149fdfbe203ac31a5e45b4108471b59737069639993fc92610` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e285-dedup-cross-audit-2026-11-25/`.

## Contents

- `E285_FINAL_REPORT.md`
- `E285_LIMITATIONS.md`
- `E285_MANIFEST.json`
- `E285_NEXT_PLAN.md`
- `E285_PREREGISTRATION.json`
- `E285_PREREGISTRATION_FREEZE.json`
- `E285_RESULTS.json`
- `E285_REVIEWER_INVITATION.md`
- `E285_REVIEWER_REGISTRY.json`
- `E285_ROWS.json`
- `E285_RUN_REPORT.json`
- `E285_SALT_REVEALED.json`
- `E285_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e285_offline.py`
