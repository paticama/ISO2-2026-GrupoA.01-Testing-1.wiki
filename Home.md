# ISO2-2026-GrupoA.01-Testing-1 — Problem 1: Parking Stay Cost Calculator

**Course:** Software Engineering II (`ISO2`) — Academic Year 2026/2027  
**Group:** `A1.01` — Superior School of Informatics (ESI), UCLM  
**Main Project Wiki:** [ISO26-ISO2-A1.01](https://github.com/paticama/ISO26-ISO2-A1.01/wiki)

---

## 1. Problem Overview
Calculates the parking stay cost from entry and exit timestamps:
- First **30 minutes** are free.
- **€0.05/min** thereafter, rounded up to the next minute when seconds > 0.
- Daily cap of **€20.00** per 24-hour block (or stay duration rule).
- Strict input validation on timestamps and decoupled CLI presentation (`SOLID` Maven structure).

---

## 2. Task Division (Three-Pair Rotation)

| Step | Activity | Pair | Members & GitHub Usernames |
| :---: | :--- | :---: | :--- |
| **Step 1** | Program Implementation (Maven + SOLID) | Pair 1 | Antonio Natán Fechete Carpea (`@antoni0C0des`) · Patricia Camacho Rivallo (`@paticama`) |
| **Step 2** | Test Case Design (EC, BVA, Error Guessing, Each-Use, Pairwise/PICT, Decision, MC/DC) | Pair 2 | Åsta Emilie Bergum (`@Aasta-EB`) · Victoria Rodríguez Álamo (`@[COMPLETAR-Victoria]`) |
| **Step 3** | JUnit 5 Test Implementation, Surefire & JaCoCo Execution | Pair 3 | Rafael Camilo Rubio Quintero (`@Rafbot5098`) · Alba de la Mata Domínguez (`@[COMPLETAR-Alba]`) |

---

## 3. Test Design Summary (12 Test Units: `U1`–`U12`)

| Criterion | Total Test Cases | Reduction vs. Combinatorial | Target Achieved |
| :--- | :---: | :---: | :---: |
| **Combinatorial (Cartesian max)** | 736 | Baseline | — |
| **Each-Use** | 157 | −78.7% | 100% partitions |
| **Pairwise (PICT)** | 288 | −60.9% | 100% 2-way pairs |
| **Decision Coverage** | 36 | — | 100% (21/21 decisions `D1`–`D21`) |
| **MC/DC Coverage** | 25 compound / 48 project-wide | — | 100% independent conditions |

---

## 4. Build & Coverage Verification

```bash
mvn clean verify
```
- **Surefire report:** `target/surefire-reports/`
- **JaCoCo coverage report:** `target/site/jacoco/index.html`