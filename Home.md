# The PDDLSIM simulator wiki

This is the official wiki for PDDLSIM, an execution simulator for PDDL[^1] domain-problem pairs, with a supporting library to define agents that interface with said simulator. This can happen locally, or via a remote, internet connection.

PDDLSIM is designed to allow the evaluation of sequential action-selection algorithms across a wide variety of tasks and environments, and was created for the Bar-Ilan University course ["Introduction to Intelligent, Cognitive, and Knowledge-Based Systems" (89-674)](https://www.cs.biu.ac.il/~galk/teach/current/intsys/). In the course, it is used as a part of the final project.

## Installation

PDDLSIM is available on [PyPI](https://pypi.org/project/pddlsim/), requiring no external dependencies. Note that PDDLSIM requires on Python 3.12 or later. Earlier, legacy versions of PDDLSIM are also available on PyPI, but are unsupported, as these use Python 2.7.

To install PDDLSIM using `pip`, run:

```bash
pip install pddlsim
```

## Usage

A guide on using PDDLSIM for simulating domain-problem pairs, and creating agents exists in the wiki. To start, see [Getting Started](wiki/Getting-Started).

## Contributing

Before you begin contribution, see [Contribution Guidelines](wiki/Contribution-Guidelines). Then, see the [Development Setup](wiki/Development-Setup) page to ready your development environment for contribution.

[^1]: Some PDDL features, mainly non-classical planning, are unsupported, and some extensions, mainly probabilistic actions and hidden information,are present.