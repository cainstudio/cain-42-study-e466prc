# e466-prc-experiment-contract-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Sign the analysis before you see the data.

| | |
|---|---|
| OMEGA seal | OMEGA-000000805 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T19:49:33Z |
| Merkle root | `6ad0cd322db58f1eed882e327909b9969fcb95b95210472841ce31caab42a759` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **EXPERIMENT_CONTRACT_SUPPORTED** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e466-prc-experiment-contract-2026-11-28/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PRC_ACCEPTANCE_REGISTRY.json`
- `PRC_DEVIATIONS.json`
- `PRC_EXTERNAL_REVIEW_STATUS.json`
- `PRC_FINAL_REPORT.md`
- `PRC_LIMITATIONS.md`
- `PRC_MANIFEST.json`
- `PRC_MEMORY.json`
- `PRC_NEXT_PLAN.md`
- `PRC_OMEGA_SEAL.json`
- `PRC_PILOT.json`
- `PRC_PREREGISTRATION.json`
- `PRC_PREREGISTRATION_FREEZE.json`
- `PRC_PUBKEY.pem`
- `PRC_PUBLIC_SUMMARY.md`
- `PRC_ROWS.json`
- `PRC_RUN_REPORT.json`
- `PRC_SIGNED_BODY.json`
- `PRC_TAMPER_RESULTS.json`
- `PRC_VERIFICATION_RESULTS.json`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_prc_offline.py`
