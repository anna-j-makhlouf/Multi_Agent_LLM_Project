
# Codex Instructions — LLM Architecture Discovery

## Project Objective
Develop a multi-agent LLM system that proposes, implements, trains, and evaluates deep learning neural network architectures.

Research question:
Can LLM-guided architecture exploration discover competitive or improved neural network architectures compared with a baseline under the same computational budget?

## Roles
- Human researcher: Defines objectives, approves experiments, and evaluates conclusions.
- ChatGPT: Helps with research design, architecture, debugging, and interpretation.
- Codex: Implements code, writes tests, debugs, and documents changes.

## Course Requirements
Follow the COE548 Final Project Guidelines.

The system must include:
- At least three distinct LLM agents using LangGraph.
- Shared state using a Pydantic BaseModel.
- At least one conditional graph edge.
- MemorySaver checkpointing.
- At least three tools, including vectorized RAG and one custom tool.
- Different toolsets for at least two agents.
- Structured output using Pydantic.
- Inspection of LangChain message types and tool calls.
- Appropriate conversation management and error handling.

## Coding Guidelines
- Use Python.
- Keep code modular and readable.
- Explain significant implementation decisions.
- Add tests for important functionality.
- Avoid unnecessary complexity.
- Do not overwrite working code without justification.
- Never invent experiment results.
- Ask before making major architectural changes.

## Experiment Rules
- Establish a reproducible baseline.
- Use consistent datasets and evaluation metrics.
- Record random seeds and hyperparameters.
- Compare models using the same training budget.
- Save metrics, configurations, and experiment results.
- Clearly distinguish hypotheses from demonstrated findings.

## Security
- Never expose API keys or credentials.
- Use environment variables and .env files.
- Never commit .env or private credentials.
- Never execute destructive commands without approval.

## After Each Coding Task
Report:
1. Files created or modified.
2. What was implemented.
3. Tests executed and their results.
4. Any errors or limitations.
5. Suggested next steps.
