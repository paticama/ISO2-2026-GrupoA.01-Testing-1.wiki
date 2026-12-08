# ISO2-2026-GrupoA01-Testing-P1 — Testing Report (Step 3)

## Work Distribution by Pairs

| Step | Task | Responsible Pair |
|---|---|---|
| **Step 1** | Program implementation (Maven) | Pair 1 — Antonio Natán Fechete Carpea & Patricia Camacho Rivallo |
| **Step 2** | Test case design (theoretical exercise) | Pair 2 — Åsta Emilie Bergym & Victoria Rodríguez Álamo |
| **Step 3** | JUnit 5 implementation, Surefire & JaCoCo | Pair 3 — Alba de la Mata Domínguez & Rafael Camilo Rubio Quintero |

- **Step 2 document (PDF):** [ISO2-2026-GrupoA01-Testing-P1.pdf](https://github.com/paticama/ISO2-2026-GrupoA.01-Testing-1/blob/main/ISO2-2026-GrupoA01-Testing-P1.pdf)
- **Branching workflow:** Step 3 JUnit tests merged via PR #2 (`claude/trusting-cori-3t5n3s` → `main`), with `develop` branch present in the repository.

---

## Test Suite Implemented (`src/test/java/iso2/grupoa01/parking`)

All tests are implemented with **JUnit 5** in the same packages as the classes under test (allowing direct testing of package-private helpers), organized with `@Nested` groups matching the Step 2 design document sections and IDs (`TC-…`, `DC-…`, `MC-…`):

| Test Class | Target Units | Tests | Design Sections Covered |
|---|---|---:|---|
| `domain/ParkingStayTest.java` | **U1, U2** (`ParkingStay`) | 37 | Sec. 4, 6 (`TC-U1-01..06`), 7 (12 pairs), 8 (`DC-01..03`), 9 (`MC-01..03`) |
| `domain/ParkingFeeCalculatorTest.java` | **U3, U4** (`ParkingFeeCalculator`) | 93 | Sec. 6 (`TC-U3-01..13`), 7 (44 pairwise + 2 delegation), U4 helpers (29), 8 (`DC-04..08`) |
| `domain/DateValidatorTest.java` | **U9, U10, U11** (`DateValidator`) | 210 | Sec. 6 (`TC-U9`, `TC-U10`, `TC-U11`), 7 (42 + 30 + 36), 8 (`DC-16..36`), 9 (`MC-04..25`) |
| `domain/InvalidStayExceptionTest.java` | **U8** (`InvalidStayException`) | 2 | Non-null and `null` messages |
| `domain/InvalidDateExceptionTest.java` | **U12** (`InvalidDateException`) | 2 | Non-null and `null` messages |
| `ui/ConsoleInputTest.java` | **U5** (`ConsoleInput`) | 24 | 22 input lines (valid, invalid dates, invalid time/format, EOF), 8 (`DC-09..10`) |
| `ui/ConsoleOutputTest.java` | **U7** (`ConsoleOutput`) | 13 | Output formatting (`showMessage`, `showPrompt`, `showCost`, `showError`) |
| `ui/ParkingConsoleTest.java` | **U6** (`ParkingConsole`) | 21 | Sec. 6 (`TC-U6-01..05`), 7 (9 Latin-square + 2 EOF), 8 (`DC-11..15`) |
| **Total** | **U1–U12** | **402** | |

---

## Execution Results (Maven Surefire)

Command executed:

```bash
./mvnw test
```

| Metric | Value |
|---|---:|
| **Tests run** | **402** |
| **Failures** | **0** |
| **Errors** | **0** |
| **Skipped** | **0** |
| **Build status** | **SUCCESS** |

---

## Code Coverage Report (JaCoCo)

Generated at `target/site/jacoco/index.html` (`jacoco-maven-plugin 0.8.16`).

| Class | Instructions | Branches | Lines | Methods |
|---|---:|---:|---:|---:|
| `iso2.grupoa01.parking.domain.ParkingFeeCalculator` *(critical)* | 97 / 97 (**100%**) | 12 / 12 (**100%**) | 21 / 21 (**100%**) | 8 / 8 (**100%**) |
| `iso2.grupoa01.parking.domain.ParkingStay` *(critical)* | 52 / 52 (**100%**) | 8 / 8 (**100%**) | 13 / 13 (**100%**) | 6 / 6 (**100%**) |
| `iso2.grupoa01.parking.domain.DateValidator` *(critical)* | 182 / 182 (**100%**) | 46 / 46 (**100%**) | 26 / 26 (**100%**) | 10 / 10 (**100%**) |
| `iso2.grupoa01.parking.domain.InvalidStayException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| `iso2.grupoa01.parking.domain.InvalidDateException` | 4 / 4 (**100%**) | — | 2 / 2 (**100%**) | 1 / 1 (**100%**) |
| `iso2.grupoa01.parking.ui.ParkingConsole` | 72 / 72 (**100%**) | — | 23 / 23 (**100%**) | 3 / 3 (**100%**) |
| `iso2.grupoa01.parking.ui.ConsoleInput` | 61 / 61 (**100%**) | 2 / 2 (**100%**) | 17 / 17 (**100%**) | 3 / 3 (**100%**) |
| `iso2.grupoa01.parking.ui.ConsoleOutput` | 29 / 29 (**100%**) | — | 11 / 11 (**100%**) | 5 / 5 (**100%**) |
| `iso2.grupoa01.parking.App` *(entry point, excluded)* | 0 / 18 (0%) | — | 0 / 3 (0%) | 0 / 1 (0%) |
| **Total Project** | **501 / 519 (96.5%)** | **68 / 68 (100%)** | **115 / 118 (97.5%)** | **37 / 38 (97.4%)** |

---

## Conclusions

- The required **80% minimum coverage threshold** is amply exceeded (**96.5%** instruction coverage, **100%** branch coverage, **97.5%** line coverage, and **97.4%** method coverage).
- All critical business-logic classes (`ParkingFeeCalculator`, `ParkingStay`, and `DateValidator`) and all UI classes (`ConsoleInput`, `ConsoleOutput`, and `ParkingConsole`) achieve **100% instruction, branch, line, and method coverage**.
- Only `App.main` remains uncovered because it solely instantiates the dependencies and delegates execution to `ParkingConsole`.