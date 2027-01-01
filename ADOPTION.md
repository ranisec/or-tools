# Adoption note

Trim fork of google/or-tools (Apache-2.0, LICENSE preserved) containing only the Python solver parts used locally (sat/linear_solver/constraint_solver/routing/graph python). Pinned ortools==9.15.6755 wheel in isolated venv, run via egress-denied launcher (unshare -rn, env scrubbed). remote_http_solve is never imported. Upstream install guidance is NOT followed. Adopted 2026-12-28.

## 로컬 적용 동기화 (2027-01-01)

- 제약 스케줄링·라우팅·배정 최적해/불가능 판정 (ortools-solver 스킬, 런처 전용, remote_http_solve import 금지).
- 사용 라우팅 정본(로컬): usage-routing.md. 모든 챗에서 최신 적용본(핀·런처·스킬)을 쓰며, 로컬 변경은 같은 회차에 이 포크에 반영한다 (2027-01-01 사용자 지시).
- 2027-01-01 라우팅 검토·보안점검(보드 Conditional) 반영: 런처 egress 차단·키 스크럽·금지 명령 차단 유지 확인, 스킬 설명에 설치 유도 문구 없음 확인.
