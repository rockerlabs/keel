- **Cloud test ledger guard tolerates concurrent sessions** (dir #929): `tests/test_cloud_brief.sh` T0 no longer
  compares a checksum of the shared real ledger, so another session's dispatch or landing check does not turn the
  suite red. It fails when a row of its own fixture repositories (`example/…`) appears or changes there, or when any
  row that was there is gone; a sweep fails when a case writes a row under another owner to a sandbox ledger.
