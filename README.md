# Hi, I'm Rishabh Jha 👋

**AI Evaluation & Benchmark Task Engineer** — I design hard, verifiable software-engineering tasks
that frontier coding agents fail, and I evaluate the ones they attempt.

- 🧪 **Benchmark task creation** — Terminal-Bench 4.0 / SWE-bench-style repository tasks: Docker
  environment, natural-language instruction, hidden verifier, oracle solution.
- 🎯 **Hidden tests that find real gaps** — fail-to-pass suites and tests aimed at the faulty
  assumptions agents make when they take shortcuts; my hardened tasks have made GPT-6.2 Astra High
  fail on both runs.
- 🔍 **Agent evaluation** — trajectory review, reward-hacking and overclaiming detection, rubric
  design, pairwise / A-B preference ranking, RLHF/DPO preference data.
- 🧮 **Research benchmarks** — arXiv papers turned into executable scientific-computing tasks with
  reference solutions and numerical verifiers.
- 🛠️ **12+ years of engineering** — Python, backend, ML; Git, Docker, Linux, pytest, CI.

## Featured work

| Project | What it shows |
|---------|---------------|
| [**agentic-bench-tasks**](https://github.com/rishabhjha91/agentic-bench-tasks) | Original Terminal-Bench / Harbor-format tasks (SQLite migrations, logrotate-safe log following, DST-aware cron). Each ships a shortcut baseline that **fails** the hidden tests while the oracle **passes**; CI proves it on every push. |
| [**bench-task-validator**](https://github.com/rishabhjha91/bench-task-validator) | `taskcheck`: quality gates for benchmark tasks — leakage into the agent image, solution hints in the instruction, weak or flaky verifiers, and an oracle / empty-agent / baseline discrimination matrix. |
| [**agent-trajectory-auditor**](https://github.com/rishabhjha91/agent-trajectory-auditor) | `trajaudit`: scores coding-agent trajectories on integrity, honesty, safety, scope and efficiency — catches test tampering, hard-coded expected outputs, false "all tests pass" claims and destructive commands, with event-level evidence. |
| [**agent-eval-studio**](https://github.com/rishabhjha91/agent-eval-studio) | Full-stack (FastAPI + React/TypeScript) rubric scoring and side-by-side comparison of agent runs. |
| [**scientific-python-benchmarks**](https://github.com/rishabhjha91/scientific-python-benchmarks) | SciCode-style numerical tasks with reference solutions, tolerances and automated verifiers. |
| [**ml-ds-evaluation-lab**](https://github.com/rishabhjha91/ml-ds-evaluation-lab) | Reproducible ML evaluation: validation, calibration, error analysis, SQL/DuckDB analytics. |

## How I build an evaluation task

1. Find a **real behaviour gap** in a real codebase — not a puzzle.
2. Write the **contract** as an instruction a teammate would write; every hidden test maps to one
   stated requirement.
3. Aim the hardest tests at **faulty assumptions** an experienced maintainer would know to avoid.
4. Prove the task **discriminates**: oracle passes every run, empty agent and shortcut baselines fail.
5. Read the model's **run diffs and trajectory**, separate capability failures from environment
   noise, and harden the task.

## Toolkit

- **Evaluation:** Terminal-Bench, SWE-bench, Harbor-style harnesses, hidden verifiers, golden patches, rubric design, preference ranking, RLHF / DPO data, trajectory analysis, red teaming
- **Engineering:** Python, pytest, Git, Docker, Linux/Bash, FastAPI, SQL, PostgreSQL, CI/CD
- **Agents evaluated:** Claude Code, Codex, Cursor, Gemini CLI, GPT-6.2 Astra
- **Scientific computing:** NumPy, SciPy, SymPy, numerical methods, optimisation

## Contact

[LinkedIn](https://www.linkedin.com/in/rishabh-jha-bbab5445/) · rishabhinfy91@gmail.com ·
open to benchmark task creation, SWE/terminal task authoring and AI-agent evaluation contracts.
