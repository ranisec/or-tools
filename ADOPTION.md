# Adoption note

Trim fork of google/or-tools (Apache-2.0, LICENSE preserved) containing only the Python solver parts used locally (sat/linear_solver/constraint_solver/routing/graph python). Pinned ortools==9.15.6755 wheel in isolated venv, run via egress-denied launcher (unshare -rn, env scrubbed). remote_http_solve is never imported. Upstream install guidance is NOT followed. Adopted 2026-12-28.
