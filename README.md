# Rulify

**Development of a self-verifiable decision engine: a symbolic execution approach for the identification and mitigation of semantic anomalies in business rules.**

## Abstract

This repository contains the source code, documentation, and validation datasets for **Rulify**, a rule engine capable of verifying decision flows through symbolic execution. The study addresses the recurring problem of failures in decision-making processes and proposes a solution capable of identifying and flagging inconsistencies—such as redundant conditions, unreachable nodes, and logical contradictions—as early as the modeling phase.

The primary objective is to demonstrate the feasibility of integrating rule engines with symbolic analysis as an automated validation mechanism. The tool was implemented as a proof of concept and evaluated through controlled tests and practical user studies, allowing evaluation of its behavior across different use cases. Ultimately, this work demonstrates that such integration is a promising approach to enhancing the reliability of rule-based systems and improving the logical coherence of the developed workflows.

**Keywords:** rule engine; symbolic execution; business rule management; formal verification; test coverage.

## Repository Organization

This repository is organized to support the reproduction of the study's results and verification of the implemented tool.

### 📚 Documentation & Artifacts (`/docs`)

Comprehensive documentation regarding the usage of the tool, test cases, and validation data.

- **[GUIDE-en.md](docs/GUIDE-en.md)**: English translation of the user guide used during user testing. Explains the syntax, operators, and how to create/debug flows.
- **[TESTS-en.md](docs/TESTS-en.md)**: English translation of the verification test suite. Describes 8 specific test scenarios (e.g., redundant conditions, unreachable paths) used to validate the symbolic execution engine.
- **User Studies Data (`docs/forms_raw/`)**:
  - **[Codebook.md](docs/forms_raw/Codebook.md)**: A "Gold Standard" Data Dictionary mapping the original Portuguese survey data to English variables for international analysis.
  - `testers-(anonymous).csv`: Anonymized profile/demographic data of the 41 participants.
  - `satisfaction-form-(anonymous).csv`: Usability and perception feedback (N=13).
- **Analysis Notebooks (`docs/users_tests/`)**: Jupyter notebooks (`.ipynb`) containing the statistical analysis of the user study results.

### 💻 Source Code

- **`/client`**: Frontend application (Vue.js + Vite) providing the visual flow editor and interaction interface.
- **`/server`**: Backend decision engine (Python + FastAPI) implementing the symbolic execution logic and rule parsing.

---

_This project is submitted as a supplementary artifact for review._
