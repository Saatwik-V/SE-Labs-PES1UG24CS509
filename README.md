<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="SE Labs: seven software engineering labs covering requirements, Agile, architecture, AI-assisted coding, static analysis, coverage and fuzzing">
</picture>

<p align="center">
<br>
<b>Course work</b> &nbsp;·&nbsp; Software Engineering, PES University &nbsp;·&nbsp; PES1UG24CS509
</p>

## The seven labs

| Lab | Topic | What is in the folder |
|---|---|---|
| [1](Lab-1/) | Requirements and use cases | A requirements table, a UML use-case diagram and a use-case flow document |
| [2](Lab-2/) | Agile in Jira | Backlog creation and a sprint simulation |
| [3](Lab-3/) | Architecture | A UML component diagram and a written justification of the architecture chosen |
| [4](Lab-4/) | AI-assisted coding | Fixing a buggy checkers game with an LLM: the chat history and a recording before and after |
| [5](Lab-5/) | Static analysis | Pylint, Flake8 and Bandit reports before and after the fixes |
| [6](Lab-6/) | Code and branch coverage | Coverage tests for a gym membership module, with before and after screenshots |
| [7](Lab-7/) | Fuzz testing | Property-based tests with Hypothesis that found and fixed input-validation bugs |

## Two results worth opening

**Lab 5, static analysis.** One script went through three tools and three fix commits. The reports in the folder show Pylint going from 3.46 to 10.00, Bandit from 3 findings to 0 (including an SQL injection fixed with a parameterised query), and Flake8 from 6 violations to 0.

**Lab 7, fuzz testing.** Hypothesis generated inputs that crashed three functions in `gym_membership.py` on `None`, empty or malformed strings, division by zero, `nan` and `inf`. The functions were hardened and the 6 fuzz tests now pass.

<details>
<summary><code>ls</code>&nbsp; where the evidence is</summary>
<br>

- Lab 4 recordings: [`checkers_with_bugs.mp4`](Lab-4/checkers_with_bugs.mp4) and [`checkers_after_fixing_bugs.mp4`](Lab-4/checkers_after_fixing_bugs.mp4)
- Lab 5: [`issues.md`](Lab-5/issues.md) lists every finding with its line number and fix, and [`reflection.md`](Lab-5/reflection.md) has the written answers
- Lab 6: [`Code_coverage.png`](Lab-6/Code_coverage.png), [`Branch_coverage_initial_analysis.png`](Lab-6/Branch_coverage_initial_analysis.png) and [`Branch_Coverage_final_report.png`](Lab-6/Branch_Coverage_final_report.png)
- Lab 7: [`Lab_7_FuzzTesting_PES1UG24CS509.pdf`](Lab-7/Lab_7_FuzzTesting_PES1UG24CS509.pdf) with the terminal screenshots

</details>
