# Changes made by Embryo-Zero (Embryo Zero Backyard Data Center Corporation) to ClickHouse

Forked from dbb0516e4 (commit dbb0516e4) on 2026-11-16. All changes are on the `embryo` branch; `git log` has the full detail.

| Date | Files | Change |
|---|---|---|
| 2026-11-16 | EMBRYO.md, LEGAL.md, CHANGES-EMBRYO.md (new) | Fork notes, legal notes and this list. No original file changed yet. |
| 2026-11-16 | README.md | Embryo name at the top; the original README follows unchanged |

- 2026-12-01: crash reports to crash.clickhouse.com OFF by default in programs/server/config.xml (send_crash_reports enabled=false).

- 2026-12-01: x86-64-v2 (no AVX) builds: clang -Wpsabi silenced (ALWAYS_INLINE 32-byte vector helpers, no ABI boundary) in base/base/itoa.cpp and src/Functions/GatherUtils/sliceHasImplAnyAll.h (push/pop). Built and tested on node-dell (i5-2400).
