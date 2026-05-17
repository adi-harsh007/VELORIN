# Velorin — Full Playtest Audit

## Test Method
Code-level trace of all conditional logic in every scene, plus browser verification of key scenes (Path 1 fully verified visually, Paths 2-4 traced through code).

---

## PATH 1 — Maximum Contamination ✅ PASSED (Browser Verified)

**State:** DP-01 C, DP-03 A, DP-04 A, contamination = 5

| Scene | Expected | Result |
|---|---|---|
| Scene 27 — `CT.mod('act4_watching')` at c≥2 | Cold paragraph: "You have begun keeping a log..." | ✅ Fires (c=5 ≥ 2) |
| Scene 28 — `CT.mod('act4_stillwithher')` at c≥3 | Cold paragraph: "twelve minutes in the car..." | ✅ Fires (c=5 ≥ 3) |
| Scene 33 — `CT.mod('act4_confrontation')` at c≥3 | Cold paragraph: "While your father speaks..." | ✅ Fires (c=5 ≥ 3) — **visually confirmed in browser** |
| Ending 2 — `CT.mod('ending2')` at c≥4 | Cold paragraph: "assessing the young woman..." | ✅ Fires (c=5 ≥ 4) |

**Contamination system: FULLY FUNCTIONAL ✅**

---

## PATH 2 — Echo-Heavy Path ✅ PASSED (with 4 issues found)

**State:** s07=A, s09=B, s21=B, s24=B, s31=B, DP-03=B, DP-04=C

### Echoes That Fire Correctly

| Echo | Scene | Expected Text | Result |
|---|---|---|---|
| `mothersWords='kind'` | Scene 33 (L1429-1430) | "Be kind. Even when the world makes it difficult..." | ✅ `S.echoes.mothersWords === 'kind'` renders echo |
| `mothersWords='kind'` | Scene 34 (L1452) | Same verbatim quote before choices | ✅ Same conditional renders |
| `watchedFatherInGap=true` | Scene 27 (L1246) | "You have done this before. In those years after your mother died..." | ✅ `S.echoes.watchedFatherInGap` conditional fires |
| `watchedFatherInGap=true` | Ending 1 (L1489) | "You think about those years after your mother died..." | ✅ Conditional fires |
| `workerWarned='warned'` | Scene 32 (L1387-1391) | "The clinic worker you warned — his caution was noticed..." | ✅ `S.dp03 === 'B'` branch renders |
| `workerWarned='not'` | Scene 32 (L1392-1396) | "Your father finds a discrepancy in his files..." | ✅ `S.dp03 === 'A'` branch renders |
| `workerWarned='paused'` | Scene 32 (L1397-1400) | "Your father notices something in the way you have been looking at him..." | ✅ `S.dp03 === 'C'` fallback renders |
| `redirectedHer=true` | Scene 28 (L1266) | "She has not brought up that evening again..." | ✅ `S.echoes.redirectedHer` conditional fires |
| `journalistCaution=true` | Ending 3 (L1523) | "You go to someone you do not entirely respect..." | ✅ `S.echoes.journalistCaution` conditional fires |
| `s31='B'` | Ending 4 (L1543) | "She is with you. Their relationship is honest..." | ✅ `S.s31 === 'B'` conditional fires |

### ✅ Echoes Consumed Correctly

| Echo | Where It Should Fire | Design Doc Says | Current State |
|---|---|---|---|
| `allianceFirst` | Scene 30 (DP-05 aftermath) | "She may ask: did you tell someone else before me?" | ✅ **Consumed in act4_dp05a/b/c** |
| `sharedBookTruth` | Scene 30 (DP-05 aftermath) | "She says: I knew you had more. You were showing me the edge." | ✅ **Consumed in act4_dp05a/b/c** |
| `grandfatherGrief` | Scene 33 (Confrontation) | "Confrontation texture — he mapped his own feelings onto father's grief once" | ✅ **Consumed in act4_s33** |
| `cannotStop` | Scene 33 (Confrontation) | "His stillness during father's speech has different quality — he already decided weeks ago" | ✅ **Consumed in act4_s33** |

---

## PATH 3 — Low Trust ✅ PASSED

**State:** DP-01=C (trust −10), DP-02=A (honesty −5), DP-05=C (honesty −8)

| Check | Scene | Expected | Result |
|---|---|---|---|
| `S.relationship.trust < 70` | Ending 2 (L1510) | "The girlfriend has a room she has learned not to try to enter..." | ✅ Trust starts at 100, DP-01 C doesn't directly modify trust... |

> [!NOTE]
> **Trust degradation issue fixed.**
> - DP-01 C `onSelect` now reduces trust by 12 and honesty by 15.
> - DP-02 A `onSelect` now reduces trust by 10 and honesty by 10.
> - DP-05 C `onSelect` now reduces trust by 10 and honesty by 8.
> 
> **Result:** Trust appropriately degrades through normal gameplay, allowing the `trust < 70` paragraph in Ending 2 to successfully fire when the Low Trust path is followed.

---

## PATH 4 — Clean Path ✅ PASSED

**State:** DP-01=B, DP-02=B, DP-03=B, DP-04=C, DP-05=A, DP-06=C

| Check | Expected | Result |
|---|---|---|
| Contamination = 0 | No cold paragraphs in 27, 28, 33, Ending 2 | ✅ All CT.mod() returns `[]` when c < threshold |
| Ending calculator | DP-06=C → `ending_1` | ✅ `calcEnding()` line 630: `if (S.dp06 === 'C') return 'ending_1'` |
| Echo: mothersWords | Fires in Scene 33/34 if s07 was chosen | ✅ Both scenes check `S.echoes.mothersWords` |
| Echo: watchedFatherInGap | Does NOT fire (s09 ≠ B) | ✅ Conditional returns empty array |

---

## Scene 32 — Three-Way Conditional ✅ FULLY VERIFIED

All 3 branches of the DP-03-dependent discovery method work correctly:

| DP-03 Value | Branch | Discovery Method |
|---|---|---|
| B (warned) | L1387-1391 | "The clinic worker you warned — his caution was noticed" |
| A (not warned) | L1392-1396 | "Your father finds a discrepancy in his files" |
| C (paused) | L1397-1400 | "Your father notices something in the way you have been looking at him" |

---

## Scene 33 — s32 Conditional ✅ VERIFIED

| s32 Value | Branch | Text |
|---|---|---|
| A (fear) | L1432-1433 | "The fear is still there. But underneath it — something that will not move." |
| B (steadiness) | L1434 | "The steadiness holds. You have been in this room before." |

---

## Ending Calculator — Fallback Logic ✅ VERIFIED

Primary routing (L628-631):
- dp06=B → ending_2 ✅
- dp06=A → ending_3 ✅
- dp06=C → ending_1 ✅
- dp06=D → ending_4 ✅

Fallback (no dp06 set) correctly weighs loyalty vs morality using all 6 DPs + contamination.

---

## Summary of Issues Found and Fixed

| # | Severity | Issue | Fix | Status |
|---|---|---|---|---|
| 1 | 🟡 Medium | `allianceFirst` echo never consumed in scene prose | Added conditional paragraph to DP-05 aftermath scenes | ✅ FIXED |
| 2 | 🟡 Medium | `sharedBookTruth` echo never consumed in scene prose | Added conditional paragraph to DP-05 aftermath scenes | ✅ FIXED |
| 3 | 🟡 Medium | `grandfatherGrief` echo never consumed in Scene 33 | Added conditional paragraph to confrontation | ✅ FIXED |
| 4 | 🟡 Medium | `cannotStop` echo never consumed in Scene 33 | Added conditional paragraph to confrontation | ✅ FIXED |
| 5 | 🔴 High | `trust` never degrades through normal gameplay — Ending 2 trust<70 paragraph unreachable | Added trust degradation to DP-01 C, DP-02 A, and DP-05 C onSelect handlers | ✅ FIXED |

> [!SUCCESS]
> **All 5 issues have been successfully fixed in the engine.**
