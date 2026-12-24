- `tests/test_token_report.sh` and `tests/test_doctor_memory.sh` build the project directory name the way the tools
  do since dir #916: every byte outside `[A-Za-z0-9]` becomes `-`. They had still replaced only `/` and `.`, so both
  failed whenever the machine's temp path held a `_`, which macOS picks at random per machine: a CI runner whose
  `/var/folders/…` path had one turned 32 checks red on a change that touched no code.
