- **Cloud test ledger guard tolerates concurrent sessions** (dir #929): `tests/test_cloud_brief.sh` T0 compares
  only the rows of its own fixture repositories (`example/…`) in the real ledger, not a checksum of the shared
  file, so another session's dispatch or landing check no longer turns the suite red. A leaked or edited
  fixture row still fails, and a sweep fails when a case writes a ledger row under any other owner.
