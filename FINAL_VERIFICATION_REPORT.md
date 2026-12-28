# Historical Exposure Verification — Redacted Replacement

## Executive summary

This document is a newly authored, redacted replacement for historical report content. It records the verified local audit conclusions without reproducing credentials, personal values, or private document content. It does not certify external repositories or copies as clean.

Historical local Git history contains strong evidence that earlier versions of `FINAL_VERIFICATION_REPORT.md` and `POST_ROLLBACK_VERIFICATION.md` included Telegram and OpenAI credential-like values. Cleanup commit `a1c9df626fce93e892cade596f144b91a9996411` changed later versions but did not remove the earlier history. Credential validity and revocation were not independently verified. The Product Owner has decided not to rotate or revoke those credentials at this stage; the Product Owner reports they remain in use in other projects. The historical exposure risk therefore remains.

Historical ChromaDB SQLite and HNSW artifacts were committed and later deleted from the tracked tree. The Product Owner confirms the corpus was demonstrational; provenance and sensitivity of every historical document were not independently verified. Local history cleanup does not establish removal from any external copy.

## Scope and evidence

The local baseline reviewed for the rehearsal was repository `C:\Dev\oss\ego-assist-flow`, branch `main`, commit `a02c2c5c0483321fa738a4c2ec31e045c0c47f05`. Six local refs were present: five branches (`main`, `master`, `fix-image`, `fix-stats`, `fix-voice`) and `refs/remotes/origin/main`; there were no tags and 18 reachable commits.

The Stage A2 audit associated historical report exposure with `5228f9d2f42280581413a3f1824199e43300750b` and the parent of the later cleanup, `4dcf82f48cff42753f0f6c9cc3e303695613f7f4`. The cleanup commit is `a1c9df626fce93e892cade596f144b91a9996411`. No credential values are reproduced here.

## Historical artifact findings

### Credential-related reports

- Historical paths: `FINAL_VERIFICATION_REPORT.md` and `POST_ROLLBACK_VERIFICATION.md`.
- The prior audit classified the historical Telegram and OpenAI material as likely real credential exposure, but did not validate values with providers.
- Current validity, revocation, provider-side access, and any remote distribution are **UNKNOWN / NOT VERIFIED**.
- Removing or replacing a later file version does not invalidate a credential or erase its earlier Git objects.

### ChromaDB

Historical files were under `data/chroma_db/`, including `chroma.sqlite3` and HNSW segment binaries. Stage A3 identified 29 historical payload blobs (11 SQLite and 18 binary blobs), with about 55.4 MB cumulative uncompressed historical blob content. These totals count versions over time, not one database's size.

Deletion commit `346ed6c9d90e8260060b25009484b4c9cbe47350` removed the directory from that tree but did not erase prior reachable history. The previous audit found 68 email-like pattern matches in selected indexed fields; values and document text were withheld. The Product Owner describes the corpus as demonstrational. This is owner confirmation, not independent document-by-document provenance verification.

### `test_proxyapi.py`

The single unique committed historical script version identified in the reviewed refs was `27d06f007c230177933af3db3b2612fefc11d9b2` and appeared in 16 reachable commit trees. Static inspection identified output of a configured URL, API-key fragments, chat response content, and raw exception details. The current approved working-tree correction removes those disclosures while retaining non-sensitive status diagnostics. The script and APIs were not executed.

## Local cleanup boundary and residual risk

The Stage A8 operation is a local rehearsal over the five branch refs. It does not publish rewritten history or inspect live GitHub state. The configured origin URL and local tracking ref are not proof of current remote state.

Whether any historical data exists in GitHub refs, forks, clones, mirrors, CI artifacts, caches, archives, or backups is **UNKNOWN / NOT VERIFIED**. Rewriting local Git history cannot guarantee deletion from those locations. No production-readiness or external-remediation claim is made.

No values from `.env` or other environment configuration were read. No credential was validated, rotated, or revoked.
