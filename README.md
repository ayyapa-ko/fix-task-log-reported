# fix-task-log-report
Fix `task.toml` with `artifacts = ["/app/report.json"]`. Purgue `solution_hint.py` from the `Dockerfile` build and pin the base image by digest. Rewrite `test_outputs.py` to assert log metric accuracy, and update `test.sh` to output to `/logs/verifier/reward.txt` with `ctrf.json`. Git init, commit, push to GitHub to pass, then make it private.
