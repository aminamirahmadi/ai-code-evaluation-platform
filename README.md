# ai-code-evaluation-platform
# Project Brief: AI Code Review Engine

## 1. Project purpose
Build a Python application that analyzes source code, identifies potential defects and quality issues, and produces a structured code review report. The application will demonstrate how to evaluate AI-generated code using automated tools and independent verification.

## 2. Users
- Software developers who want to review their code before submitting it.
- Engineering teams that want consistent, automated code quality checks.
- AI software evaluators who need to assess generated code.

## 3. Inputs
The application accepts:
- Python source code files (`.py`).
- A description of what the code is supposed to do.
- Optional test cases.
- Optional review settings, such as security, performance, readability, and correctness.

## 4. Outputs
The application generates:
- A list of identified problems.
- Severity levels: Critical, High, Medium, Low.
- File names and line numbers associated with findings.
- Explanations of why each issue matters.
- Suggested corrections.
- Automated test results.
- An overall quality score and review summary.

## 5. Non-goals
The first version will NOT:
- Support every programming language.
- Automatically modify or deploy production code.
- Guarantee that all bugs are detected.
- Execute arbitrary untrusted code directly on the host machine.
- Replace human code reviewers.

## 6. Risks
- AI may report problems that do not actually exist (false positives).
- AI may miss real defects (false negatives).
- Tests may not cover all edge cases.
- Running submitted code may introduce security risks.
- AI API usage may introduce cost and latency.
- Results may vary between AI model versions.

## 7. Success criteria
The project is considered successful when:
- It accepts and analyzes Python source files.
- It detects known issues in a predefined collection of examples.
- It runs automated tests and reports their results.
- Every reported issue includes an explanation and supporting evidence.
- It distinguishes confirmed findings from AI suggestions.
- It produces a readable JSON and Markdown report.
- It has automated tests covering at least 80% of core application code.
- It runs locally on Ubuntu using documented setup instructions.

## 8. Proposed technology
- Python 3.12+
- FastAPI
- Pydantic
- Pytest
- Ruff
- Mypy
- Bandit
- OpenAI API (optional AI review component)
- Docker for controlled execution environments
