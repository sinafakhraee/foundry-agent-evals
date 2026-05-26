# Microsoft Foundry Evaluation Playbook

This repository contains sample code and notebook-based examples for evaluating agentic solutions in Microsoft Foundry using built-in evaluators such as `builtin.groundedness` and `builtin.tool_call_accuracy`.

It is intended for multi-stage systems that use retrieval, validation, tool selection, and grounded answer generation rather than a single model call. The examples show how to evaluate both the quality of the final answer and the behavior that led to it.

Modern AI systems need objective, repeatable quality checks before and after deployment. This repo provides practical notebook-based implementations aligned to official Microsoft Foundry SDK, Foundry portal, and evaluator guidance.

It emphasizes:

- evaluator-driven quality assurance
- reproducible runs with inline datasets
- clear mapping between test data and evaluator inputs
- interpretation of run-level and item-level evaluation output
- support for layered evaluation of retrieval, orchestration, and answer generation stages

## Portal vs SDK for Evaluation

Both the Foundry portal and the Foundry SDK support robust evaluation workflows. Use them together:

### Portal strengths

- Fast setup for non-developers and cross-functional review
- Visual run history and report exploration
- Convenient evaluator selection and data mapping checks for `builtin.groundedness`, `builtin.tool_call_accuracy`, and other built-in evaluators
- Useful for collaborative triage and governance review

### SDK strengths

- Full automation for CI/CD and scheduled evaluation
- Version-controlled evaluator configuration and datasets
- Programmatic result retrieval for dashboards and regression checks
- Easier integration with testing pipelines and release gates

### How this applies to agentic systems

For a multi-stage architecture, the evaluation strategy should reflect the system boundaries:

- Retrieval and validation stage: measure whether the right source material is surfaced and filtered.
- Orchestration stage: measure whether the agent chooses the right tools and follows a sensible loop.
- Answer generation stage: measure whether the final response is grounded in the retrieved evidence.

This repository focuses on the last two layers with notebook examples for groundedness and tool call accuracy, while using the same cloud evaluation foundation that can be extended to retrieval and end-to-end checks.

### Recommended practice

- Use the portal first to validate evaluator choice and expected score behavior.
- Move validated configurations into SDK-driven notebooks/scripts for automation.
- Track pass rates and evaluator-specific trends over time.

## Repository Structure

```text
foundry-agent-evals-repo/
  README.md
  requirements.txt
  .env.example
  .gitignore
  notebooks/
    groundedness_evaluation.ipynb
    tool_call_accuracy_evaluation.ipynb
```

## Prerequisites

- Python 3.10+
- A Microsoft Foundry project
- Foundry User role on the target project
- A deployed GPT model for AI-assisted evaluators (for example, `gpt-5-mini`)
- Azure authentication configured locally (`az login` recommended)

## Environment Configuration

Copy `.env.example` to `.env` and update values:

- `FOUNDRY_PROJECT_ENDPOINT`: Project endpoint of the form
  `https://<account-name>.services.ai.azure.com/api/projects/<project-name>`
- `FOUNDRY_MODEL_NAME`: GPT deployment name to use as evaluator judge model (for example, `gpt-5-mini`)

## Setup

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Then open and run notebooks under `notebooks/`.

## Notebook 1: Groundedness Evaluation

`notebooks/groundedness_evaluation.ipynb` demonstrates:

- creating a `DataSourceConfigCustom` schema for context/query/response
- configuring `builtin.groundedness`
- mapping evaluator fields with `{{item.*}}`
- creating an eval definition and inline-data eval run
- polling run status and reading output items plus the report URL

Groundedness helps determine whether responses are supported by the provided context. This is the right fit for grounded answer generation, post-retrieval synthesis, and other evidence-backed response flows.

## Notebook 2: Tool Call Accuracy Evaluation

`notebooks/tool_call_accuracy_evaluation.ipynb` demonstrates:

- schema design for query/tool definitions/tool calls/response
- configuring `builtin.tool_call_accuracy`
- mapping evaluator fields for complex structured content
- submitting inline examples with single and multi-tool interactions
- retrieving detailed output for failure analysis

Tool call accuracy helps validate whether selected tools and arguments are appropriate for the task. This is the key evaluator for orchestration quality in agentic systems with search, validation, and action loops.

## Evaluation Layers Covered Here

This repository is aligned to a practical agentic evaluation model:

- Retrieval and validation quality: use Foundry datasets and quality metrics to test whether the right evidence is selected and summarized.
- Orchestration quality: use `builtin.tool_call_accuracy` to verify tool choice and argument correctness.
- Answer quality: use `builtin.groundedness` to verify the final response stays faithful to the provided context.

The notebooks provide the concrete SDK pattern for running these checks in the cloud, while the portal provides a visual way to inspect, compare, and share the same runs.

## Interpreting Results

In run output:

- `score` provides evaluator-specific numeric quality signal
- `label` indicates pass/fail based on thresholding
- `reason` explains score assignment for judge-based evaluators
- `details` (when present) includes richer diagnostics for troubleshooting

At aggregate level, monitor:

- overall pass rate
- per-evaluator pass rate
- regression deltas across runs

For agentic systems, also look for failure patterns such as:

- tool selection mistakes
- missing or weak grounding in the final answer
- evidence loss across intermediate stages
- inconsistent behavior between retrieval, orchestration, and answer generation

### Important Notes About Sample Data And Scores

- The question/answer/context examples in these notebooks are manually synthesized showcase data created for evaluation demonstration.
- They are not raw GPT outputs from a production conversation.
- A small number of examples are intentionally incorrect or ungrounded to verify that evaluators correctly flag failures.
- In these notebook runs, GPT is used as the evaluator judge model (configured via `FOUNDRY_MODEL_NAME`) to score groundedness and tool-call behavior.
- Therefore, failed rows in the report indicate evaluator behavior on test cases and should not be interpreted as accidental model response mistakes.

## View Reports In Foundry Portal

After you run the notebooks, each run prints a `Report URL`.
Open that link to jump directly to the run details under **Build > Evaluations** in Microsoft Foundry.

### Groundedness run report (portal)

![Groundedness evaluation report in Foundry portal](groundness-eval.png)

### Tool call accuracy run report (portal)

![Tool call accuracy evaluation report in Foundry portal](tool_call_accuracy_eval.png)

## Operational Guidance

- Start with small, representative inline datasets to validate mappings.
- Expand to versioned JSONL/CSV datasets for release gating.
- Keep evaluator config and test data in source control.
- Pair portal review with SDK automation to close the experimentation-to-production gap.

## References

- Cloud evaluation in Foundry SDK:
  https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/cloud-evaluation?tabs=python
- Evaluate agents in Foundry:
  https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluate-agent
- Azure SDK evaluation samples overview:
  https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/ai/azure-ai-projects/samples/evaluations/README.md
- Groundedness sample:
  https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/ai/azure-ai-projects/samples/evaluations/agentic_evaluators/sample_groundedness.py
- Tool call accuracy sample:
  https://github.com/Azure/azure-sdk-for-python/blob/main/sdk/ai/azure-ai-projects/samples/evaluations/agentic_evaluators/sample_tool_call_accuracy.py
- Built-in evaluators:
  https://learn.microsoft.com/en-us/azure/foundry/concepts/observability#what-are-evaluators
- Evaluation results in the portal:
  https://learn.microsoft.com/en-us/azure/foundry/how-to/evaluate-results

## License

This repository is intended as a reference implementation for internal evaluation workflows.
Review and adapt for your organization’s compliance, security, and release policies.
