
# AI Neural Network Doctor

A multi-agent LLM application that investigates, modifies, retrains, and evaluates existing neural networks.

Built as a practical project for COE548 — Large Language Models.

## Overview

Neural networks can perform poorly for many reasons, including overfitting, underfitting, unsuitable architectures, and training configuration issues.

AI Neural Network Doctor aims to help users investigate these problems through a collaborative system of LLM agents.

The application will use LangGraph to coordinate diagnosis, research, modification, and evaluation.

## Planned Features

- TensorFlow/Keras model inspection
- Training metrics analysis
- Multi-agent diagnosis
- Vectorized RAG for troubleshooting
- Structured model modification proposals
- Automatic model retraining
- Experiment comparison
- Conditional improvement loop
- LangGraph memory
- Final diagnostic report
- Best-model preservation

## Agents

### Diagnosis Agent
Investigates model architecture, metrics, and potential problems.

### Research Agent
Retrieves relevant troubleshooting knowledge using RAG.

### Modification Agent
Proposes validated model and training changes.

### Evaluation Agent
Compares experiment results and determines whether to continue.

## Technology Stack

- Python
- LangGraph
- LangChain
- Gemini API
- TensorFlow/Keras
- Pydantic
- ChromaDB
- pytest

## Planned Workflow

1. Upload existing neural network and dataset.
2. Inspect model and training metrics.
3. Diagnose potential problems.
4. Retrieve relevant troubleshooting guidance.
5. Propose a modification.
6. Apply and validate the modification.
7. Retrain the model.
8. Evaluate the result.
9. Repeat if appropriate.
10. Produce a report and retain the best model.

## Project Status

In development.

Features listed above are planned and should not be considered implemented until verified.

## Development Documentation

- [Project Plan](PROJECT_PLAN.md)
- [Testing Plan](TESTING_PLAN.md)
- [Codex Instructions](AGENTS.md)

## Installation

Installation instructions will be added after the project foundation is implemented.

## Usage

Usage instructions will be added as features are completed.

## Security

API keys must be provided through environment variables.

Do not commit credentials or execute untrusted uploaded code.

## Course

COE548 — Large Language Models

Final project deadline: December 5, 2026.
