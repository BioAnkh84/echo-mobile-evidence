# BTDS — Echo Mobile GEN2

Public experimental evidence repository for Echo Mobile and Echo Root VE.

## Public Evidence Pack 001 (PEP001)

[Read the complete evidence pack](PEP001/README.md) | [Acceptance results](PEP001/ACCEPTANCE_RESULTS.json) | [Crash recovery](PEP001/CRASH_RECOVERY.json) | [Human-readable test results](PEP001/PUBLIC_RESULTS.txt) | [Device environment](PEP001/DEVICE.json)

PEP001 records 146/146 selected historical acceptance checks across six integrity-checked evidence packages, including 60 checks across six actual SIGKILL injection points. The reported experiments cover bounded seccomp containment, Landlock filesystem restrictions, native AI inference, interactive authorization, single-use authority, recovery and broker controls on a Galaxy S26 Ultra (SM-S948U).

All six recovery cases required renewed authority and rejected replay without automatic retry.

**Evidence status:** Sanitized internal experimental results; independent reproduction pending. This is not a production certification, universal mediation claim, or standalone reproduction kit. Counts include regression checks, not all attempted tests or unique security properties. The original experiment records and implementation are not included.

## Verify the published documents

```sh
git clone https://github.com/BioAnkh84/echo-mobile-evidence.git
cd echo-mobile-evidence/PEP001
sha256sum -c SHA256SUMS
```

The six evidence document hashes are preserved from the reviewed disclosure package. [Original manifest fingerprints](PEP001/ORIGINAL_MANIFEST_FINGERPRINTS.json) identify the original private evidence packages; they cannot be independently checked without those original artifacts.

Archive provenance (archives not hosted here):
- Original phone-generated ZIP SHA-256: `81bdb8daa1daf431821d37f6c83912e152f61dae0fe56a1bddca68ba8a5150bc`
- Repacked review ZIP SHA-256: `d683c2d2301057fbb75e82b7572db3883a74eb2782bfd80d32e60b62ee447cde`

The archive hashes differ because of repackaging. Individual evidence document hashes match. Document integrity does not establish independent execution or reproduction.

## Next assurance milestone

Define a bounded reproduction protocol and release an appropriate test harness and fixtures. Independent reviewers should report negative as well as positive results. A separately implemented reference harness would validate that harness, not automatically validate the private implementation.

Related public governance repository: [Echo Root VE](https://github.com/BioAnkh84/echo-root-ve).

**State may be restored. Authority must be renewed.**

Trust proven, not assumed. Proposal does not equal permission.
