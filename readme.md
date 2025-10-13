# Mini-ML Interpreter

A lightweight interpreter for a miniature ML-style functional language. The goal of the
project is to provide a compact, well-documented reference implementation that demonstrates
lexing, parsing, evaluation, and (eventually) type inference for a strongly typed functional
language. This repository is intended for educational purposes and experimentation.

## Table of Contents
- [Project Status](#project-status)
- [Features](#features)
- [Architecture Overview](#architecture-overview)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Project Status
The interpreter is currently under active development. At the moment the repository holds the
project skeleton and planning documentation. Core components such as the lexer, parser, abstract
syntax tree, and evaluator are being prototyped. Expect frequent changes while the first
functional prototype is assembled.

## Features
The project aims to support the following capabilities:

- Expression evaluation for integers, booleans, tuples, and records.
- First-class functions with lexical scoping and closures.
- Pattern matching, `let` bindings, and recursive definitions.
- A small standard library with arithmetic, comparison, and list helpers.
- Clear errors with human-friendly messages and source code highlights.
- Optional Hindley–Milner style type inference once the core runtime is stable.

> **Note:** Many of these features are aspirational and not yet implemented. They are tracked in
the [Roadmap](#roadmap) section below.

## Architecture Overview
The interpreter will be built in layered stages:

1. **Lexer** – Breaks the input source into a stream of tokens while recording location
   metadata for diagnostics.
2. **Parser** – Converts tokens into an abstract syntax tree (AST) using a recursive descent
   strategy tailored to the language grammar.
3. **Semantic Analysis** – Performs scope resolution, detects unused or shadowed bindings, and
   prepares information needed by later phases.
4. **Evaluator** – Executes the AST within an environment, producing a final value or runtime
   error.
5. **(Planned) Type Inference** – Applies Hindley–Milner inference to catch mistakes prior to
   execution.

Each layer is designed to be testable in isolation and accompanied by examples that explain the
behaviour of the interpreter.

## Getting Started

### Prerequisites
The initial implementation targets Python 3.11 and relies only on the standard library. You will
need the following tools for development:

- Python 3.11+
- [Poetry](https://python-poetry.org/) for dependency management (to be introduced alongside the
  interpreter code)
- [pre-commit](https://pre-commit.com/) for automatic formatting and linting hooks

### Installation
The repository currently contains documentation only. Once the interpreter sources are pushed,
installation will follow the typical Python project workflow:

```bash
# Clone the repository
 git clone https://github.com/<your-username>/mini-ml-interpreter.git
 cd mini-ml-interpreter

# Install dependencies (command will be updated when Poetry configuration lands)
 poetry install
```

## Usage
Usage instructions will expand alongside the interpreter implementation. The long-term plan is to
expose both a command-line interface and a Python API. Anticipated commands include:

```bash
# Run a source file
mini-ml run examples/factorial.ml

# Start an interactive REPL
mini-ml repl
```

Example programs, including arithmetic expressions, recursive functions, and list processing, will
be documented once the evaluator is finalized.

## Testing
Automated tests will be added to validate each subsystem. Expect the following tools to be used:

- `pytest` for unit and integration tests
- `coverage` for measuring test completeness
- `ruff` or `flake8` for static analysis of the Python source

Detailed testing instructions will accompany the first implementation commits. Continuous
integration (CI) workflows will run the test suite and linters on each pull request.

## Project Structure
The planned structure of the repository is outlined below. Directories will be populated as
features are implemented.

```
mini-ml-interpreter/
├── src/mini_ml_interpreter/   # Package containing the interpreter modules
├── examples/                  # Sample programs demonstrating language features
├── tests/                     # Unit and integration tests
├── docs/                      # Additional guides and design notes
├── pyproject.toml             # Project metadata and dependency definitions
└── README.md                  # Project overview (this file)
```

## Roadmap
- [ ] Implement lexer and token definitions
- [ ] Parse expressions, `let` bindings, and function definitions
- [ ] Build evaluator for expressions and functions
- [ ] Provide a REPL and command-line interface
- [ ] Add type inference and static analysis
- [ ] Publish design documentation and tutorials

Progress on each item will be tracked through GitHub issues and milestones.

## Contributing
Contributions are welcome! If you would like to help:

1. Open an issue describing the bug or feature request.
2. Fork the repository and create a feature branch.
3. Submit a pull request with a clear summary, tests, and documentation updates.

Please adhere to the project's code of conduct (to be published) and ensure that your changes are
covered by tests where possible.

## License
The intended license for this project is MIT. The full license text will be included once the
initial codebase is pushed. If you require a different licensing arrangement, please open an
issue to discuss it.

