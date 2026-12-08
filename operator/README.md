# AgentRally Operator examples

Complete Agent deployments for
[AgentRally Operator](https://github.com/chizhang21/agentrally-operator).

| Project | Purpose | Requirements beyond the Operator |
| --- | --- | --- |
| [HTTP API Agent](http-api-agent/README.md) | Minimal Agent for verifying deployment, HTTP calls and suspend/resume | None in default demo mode |
| [OpenClaw](openclaw/README.md) | Resident personal assistant with persistent state | Gateway token and filesystem storage; model/channel setup for application use |
| [Hermes Agent](hermes/README.md) | Private OpenAI-compatible API with retained sessions | Baseline namespace, filesystem storage, Hermes API bearer key, OpenAI-compatible provider base URL, API key and model ID |

Start with HTTP API Agent to check your installation.
It uses a public image and returns a fixed response without model requests.
OpenClaw demonstrates a retained workspace and application configuration.

Basic CRs and configuration references are in the
[Operator repository](https://github.com/chizhang21/agentrally-operator/tree/main/examples).

## Prerequisites

Install AgentRally Operator and agent-sandbox Core and Extensions using the
[Operator quick start](https://github.com/chizhang21/agentrally-operator#quick-start).
For custom Helm settings, see the
[installation guide](https://github.com/chizhang21/agentrally-operator/blob/main/docs/installation.md).

The revision-upgrade examples require an Operator that updates the Pod within its existing Sandbox.
Check that `kubectl explain agentinstance.status.update` succeeds with the CRDs installed by your chart.
If the field is absent, use the [installation instructions for the current source](https://github.com/chizhang21/agentrally-operator/blob/main/docs/installation.md#local-development-and-testing) before following the upgrade steps.

The manifests use `arally.io/v1alpha1` and work with a standalone Operator.
Application verification uses port-forward or exec.
The optional Connector relays Orchestrator management requests.
Each application guide covers its storage and credential requirements.
Run its commands from this repository's root.

## Deployment order

1. Apply the AgentGroup and wait for `Ready`.
   The Operator creates its dedicated namespace.
2. Create any required Secrets and external PVCs in that namespace.
   The default HTTP API Agent skips this step.
3. Apply the AgentDefinition and AgentInstance.
4. Wait for the AgentInstance to become ready, then run the application's verification steps.

Keep credentials outside versioned files.
The optional HTTP Secret template contains placeholders only.
Use ignored `secrets/` files or your existing secret manager for real values.

## Use and verify

- [HTTP API Agent](http-api-agent/README.md#call-and-verify): forward its port, call `/healthz`
  and `/chat`, then [suspend and resume](http-api-agent/README.md#suspend-and-resume).
- [OpenClaw](openclaw/README.md#verify-and-configure): check Gateway health, configure the
  application and run the optional [lifecycle test](openclaw/README.md#run-the-openclaw-test).

## Lifecycle and GitOps

Select the manifests for one application as the GitOps source.
Exclude the HTTP and Hermes placeholder Secret manifests from automatic reconciliation.
Provide Secrets through your chosen secret manager.
Keep image sources and test scripts outside the deployment scan.
Configure dependency ordering so Group namespace creation finishes before namespaced
resources are applied.

AgentInstances run by default.
Add `spec.operatingMode: Suspended` to pause one; remove that field to resume.
Change the manifest in Git when a GitOps controller owns the resource.

Changing a definition publishes a new revision.
Existing instances retain their accepted revision, including through suspend/resume.
Apply the updated definition and wait for its current-generation `Ready` condition.
Read its `status.currentRevision`.
Set only the target AgentInstance's `spec.revision` to that hash.
The Operator replaces its Pod and retains its Sandbox and PVC.
Other Instances keep their accepted revisions.
To restart the same revision, change `spec.restartToken`.
Pin images by digest when reproducible execution matters.

Delete an instance and wait for execution cleanup before deleting its definition.
Retain external PVCs and their Groups when keeping workspace data.
Configure GitOps pruning accordingly.
