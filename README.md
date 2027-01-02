# DAG Doctor integration

[Sameagol Studios](https://sameagolstudios.com/dag-doctor) · [Setup guide](https://sameagolstudios.com/dag-doctor/docs) · [Sample run](https://sameagolstudios.com/dag-doctor/demo) · [Synthetic sample ZIP](https://mcp.sameagolstudios.com/dag-doctor/demo/demo.zip)

The Studio sample uses synthetic data and needs no account. Studio signup is private. The hosted instructions below apply to existing organizations. Keep credentials on the service that issued them.

<!-- contentsweep-proven-capability:begin -->
> Hand the next on-call engineer an evidence-linked diagnosis from an Airflow export.

An evidence-linked incident diagnosis with the next verification step, plus a missing-context decision for the incomplete export.

Exported Airflow 3.2/3.3 DAG source and incident context. No live production access, imported customer code or automatic fixes. Five trials per verified organization; $20/20 hosted reports. Free local tools. Missing context, unsupported input and platform failures consume no credit.

The executor-mismatch demo returns DD-RUNTIME-006 with evidence. Removing the run ID produces needs_context without a hosted report debit.

[Setup guide](https://sameagolstudios.com/dag-doctor/docs) · [Workflow example](demo/README.md) · [Recorded output](demo/expected.json)
<!-- contentsweep-proven-capability:end -->


Connect to `https://mcp.contentsweep.ai/v1/dag-doctor/mcp/` with a verified organization's `X-API-Key`. Follow upload → preview → quote → start → poll → report. Keep the original quote/idempotency key on retries. Local stdio `diagnose_airflow_dag` is available through the standalone `dagdoctor-mcp` executable.

The hosted tool never accepts server paths. Upload actual relative Python source files and exported incident context. Use `examples/executor-mismatch/bundle.json` for an owned synthetic upload.

The adjacent server manifest is prepared release metadata. Availability, public Registry acceptance, sandbox payment qualification, live purchasing and independent adoption are separate facts; consult the product release receipt before claiming them.

## Free local tools

Install [DAG Doctor 1.0.1 from PyPI](https://pypi.org/project/contentsweep-dag-doctor/1.0.1/) in a Python 3.12 or later virtual environment. Include the `mcp` extra for the local stdio server.

```sh
python3.12 -m venv .venv-dag-doctor
.venv-dag-doctor/bin/python -m pip install 'contentsweep-dag-doctor[mcp]==1.0.1'
.venv-dag-doctor/bin/dagdoctor diagnose examples/pool-wait/source --runtime-context examples/pool-wait/incident.json --format json
```

The example paths above refer to the prepared distribution bundle. Local MCP command: `.venv-dag-doctor/bin/dagdoctor-mcp`; tool: `diagnose_airflow_dag`. This local-only wheel has no hosted billing code. Local findings may produce exit 2, missing context exit 3, invalid input exit 5.

## Is a queued Airflow task waiting for a pool slot?

A log saying the pool is full gives you a lead. To tie that log to a particular task attempt, check the run identifier too. The [DAG Doctor sample ZIP](https://sameagolstudios.com/dag-doctor/demo) includes two pool incidents with identical task names and different evidence.

Run this beside the extracted `fixtures` directory with Python 3. It compares the saved reports without importing a DAG or connecting to Airflow.

```python
import json
from pathlib import Path
for case in ("pool-wait", "pool-wait-missing-context"):
    report = json.loads(Path("fixtures", case, "report.json").read_text())
    diagnosis = report["metadata"]["diagnosis"]
    print(report["verdict"], diagnosis["primary_cause"], diagnosis["missing_context"])
```

Expect `diagnosed DD-RUNTIME-004 []` and `needs_context DD-RUNTIME-004 ['run_id']`. The same candidate appears twice. Only the first incident identifies the run.

Compare the two `incident.json` files. The complete one includes `run_id` set to `example-run`. For your own incident, recover the actual run ID from the matching task record, then check the assigned pool and available slots at the time of the wait. If the run is uncertain, keep the incident open. A pool warning by itself is a poor reason to increase capacity.

## Reproduce a branch and join incident

After the local PyPI install, run this from the public example repository:

```sh
case_dir=demo/fixtures/branch-join
.venv-dag-doctor/bin/dagdoctor diagnose "$case_dir/source" \
  --runtime-context "$case_dir/incident.json" --airflow-version 3.3.1 --format json > branch-join-report.json
```

Exit 2 accompanies the `needs_review` report. The report identifies the branch/join conflict as `DD-RUNTIME-001` and links the finding to the DAG source and exported run. Repeat with `demo/fixtures/branch-join-missing-context` to get exit 3 and the missing `runtime_context.run_id`. Ask for the original run ID and the matching upstream task attempts before drawing a conclusion about the exact failed attempt. [Airflow task-instance and attempt-log reference](https://airflow.apache.org/docs/apache-airflow/3.3.1/stable-rest-api-ref.html)

<!-- contentsweep-product-demo:begin -->

## Examples and distribution

The checked-in `examples/` contain owned synthetic inputs and qualified reference reports. Install the maintained skill using the public-source instructions below. The engine and MCP connection are separate setup steps. `server.json` describes the hosted MCP interface; catalog acceptance and client qualification are tracked separately. Internal qualification does not establish customer adoption.

<!-- contentsweep-skill-distribution:begin -->
## Install the agent skill

Install this skill in the intended project, then choose the coding agents you use:

```sh
npx skills add SameagolStudios/dag-doctor --skill diagnose-airflow-exports
```

For Claude Code, add the Sameagol Studios marketplace and install this product:

```sh
claude plugin marketplace add SameagolStudios/supplier-feed-examples
claude plugin install contentsweep-dag-doctor@contentsweep
```

The marketplace contains Supplier Feeds, Data Quality Gate, Inspector, Schema Mapper, DAG Doctor and Deployment Fixer. Each plugin loads its existing product skill and companion references. Installation grants no upload, spending, business-rule approval or destination-write permission. MCP connections and runtime dependencies are configured separately using the bundled [agent setup](skills/diagnose-airflow-exports/references/hosted-workflow.md). Review the supported scope, privacy, free/local options and current hosted pricing before use.
<!-- contentsweep-skill-distribution:end -->

<!-- contentsweep-client-distribution:begin -->
## Gemini, Kilo, Cline and Cursor

Proven exported Airflow incident diagnosis with evidence-linked findings. Repeatable hosted and free local demos show executor mismatch and context stops.

Follow [client installation and recovery](CLIENTS.md). Native configuration examples, required settings, the existing skill and supported scope are included. Catalog submission and acceptance are recorded separately.
<!-- contentsweep-client-distribution:end -->

<!-- contentsweep-product-demo:begin -->
## Reproduce the product demo

Diagnose an exported Airflow executor mismatch.

[Sample walkthrough](https://sameagolstudios.com/dag-doctor/demo) · [Runnable package](demo/README.md) · [Native agent evidence](demo/agent-evidence.json)

Owned synthetic input, actual recorded output, expected stop cases, checksums, installation and pricing. The page reports native agent verification separately from deterministic MCP checks. Live hosted execution uses your own private credentials and explicit evaluation allowance.
<!-- contentsweep-product-demo:end -->

## Is an Airflow branch join skipping a task or following a failed upstream?

A branch can skip an upstream task intentionally. A task marked `upstream_failed` in an exported incident needs a separate check. In the [DAG Doctor branch-join fixture](https://sameagolstudios.com/dag-doctor/demo), the source and the incident both say something useful about the same join.

Run this beside the extracted `fixtures` directory. It reads saved evidence only.

```python
import json
from pathlib import Path

case = Path("fixtures", "branch-join")
incident = json.loads((case / "incident.json").read_text())
report = json.loads((case / "report.json").read_text())
print(incident["task_id"], incident["state"])
print([finding["id"] for finding in report["findings"]])
print(report["verdict"], report["metadata"]["diagnosis"]["primary_cause"])
```

Expect `join upstream_failed`, findings `DD-TRIGGER-001` and `DD-RUNTIME-001`, and `needs_review` with the runtime cause candidate `DD-RUNTIME-001`. The first finding concerns the join’s default success requirement. The runtime evidence points toward an upstream failure in this run. Check the state and logs of the selected upstream task before changing the trigger rule. If the selected task failed, a join rule change would leave that failure unresolved. If an unselected task was intentionally skipped, test the desired join behavior on a separate fixture.

[Download the branch source and sampled incident](https://sameagolstudios.com/dag-doctor/demo).

## What should you check when an Airflow task’s executor is missing from an export?

The incident in the [DAG Doctor executor fixture](https://sameagolstudios.com/dag-doctor/demo) selects KubernetesExecutor. The supplied topology names LocalExecutor. The comparison can point to the right settings to inspect. An incomplete export can also explain the difference.

From the extracted demo, run this Python 3 comparison. It reads the saved incident and diagnosis without connecting to a deployment.

```python
import json
from pathlib import Path

case = Path("fixtures", "executor-mismatch")
incident = json.loads((case / "incident.json").read_text())
report = json.loads((case / "report.json").read_text())
print(incident["executor"], sorted(incident["executor_topology"]))
print(report["verdict"], report["metadata"]["diagnosis"]["primary_cause"])
```

Expect `KubernetesExecutor ['LocalExecutor']` and `needs_review DD-RUNTIME-006`. Compare the exported task’s executor setting with topology from the same deployment and run. If they agree in the live evidence, correct the export before acting; if they disagree, ask the operator which configuration applies to that task. The fixture gives a reason to investigate and does not establish that a live cluster lacks an executor.

[Download the incident and saved diagnosis](https://sameagolstudios.com/dag-doctor/demo).

## Why check for network calls when an Airflow scheduler loads a DAG?

An external lookup placed at the top of a DAG file may run while the scheduler parses the file. A call in an ordinary function body runs when something invokes it. That distinction matters when you investigate a slow or unreliable import.

This Python 3 example compares the two shapes of a small fictional source file. It parses strings as syntax and sends no requests.

```python
import ast

cases = {
    "module": "import requests\nrequests.get('https://example.invalid/')\n",
    "function": "import requests\ndef get_data():\n    requests.get('https://example.invalid/')\n",
}
for name, source in cases.items():
    tree = ast.parse(source)
    top_calls = [node for node in tree.body
                 if isinstance(node, ast.Expr) and isinstance(node.value, ast.Call)]
    print(name, len(top_calls))
```

Expect `module 1` and `function 0`. DAG Doctor’s static check flags the synthetic top-level call under `DD-PARSE-002`. Remove the import-time dependency from a copy and compare the report. A static check can point to the call site. Use scheduler logs and timing from the matching deployment to establish which work actually ran during parsing.

[See a saved DAG source and incident comparison](https://sameagolstudios.com/dag-doctor/demo).
