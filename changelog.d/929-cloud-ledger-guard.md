- **Cloud test ledger guard tolerates concurrent sessions** (dir #929): compare only the cloud-brief
  suite's fixture-repository rows in the real ledger, rather than a checksum of the shared file.
  Foreign dispatches and landing checks no longer cause a false failure; leaked fixture rows and edits
  still fail the guard. Regression cases use sandboxed stand-ins, including background foreign writers.
