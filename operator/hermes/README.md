# Hermes Agent with a retained home

This example runs [Nous Research Hermes Agent v0.23.6](https://github.com/NousResearch/hermes-agent/tree/v0.23.6) with its OpenAI-compatible API. The listener binds to Pod loopback. No Service, Gateway or public route is configured by the example.

Run these commands from the `agentrally-examples` repository root.

## Deploy

Install the [Operator and agent-sandbox prerequisites](../README.md#prerequisites). Use a default filesystem StorageClass that permits the image's boot process to initialize and change ownership of `/opt/data`. If needed, select a different class in [03-workspace.yaml](03-workspace.yaml).

The [upstream image](https://github.com/NousResearch/hermes-agent/blob/v0.23.6/website/docs/user-guide/docker.md) starts s6 as root and runs the gateway as the `hermes` user. For this reason the example uses an administrator-created `Baseline` Group and an `AnyUID` Definition. The dedicated ServiceAccount has no example-granted RBAC or mounted API token. Do not relax an existing tenant namespace to run this example.

```sh
kubectl apply -f operator/hermes/01-group.yaml
kubectl wait agentgroup/hermes --for=condition=Ready --timeout=2m
kubectl apply -f operator/hermes/02-serviceaccount.yaml
kubectl apply -f operator/hermes/03-workspace.yaml
```

Make a private copy of [04-secret.yaml](04-secret.yaml) outside the repository. Set `CUSTOM_PROVIDER_API_KEY` to the API key issued by your upstream provider. Set `API_SERVER_KEY` to a separate value generated with `openssl rand -hex 32`; this key authorizes inbound access to Hermes and its tools. Do not commit the populated Secret.

In [05-definition.yaml](05-definition.yaml), replace `REPLACE_WITH_CUSTOM_PROVIDER_BASE_URL` with your provider’s OpenAI-compatible API base URL (including `/v1` if required) and `REPLACE_WITH_CUSTOM_PROVIDER_MODEL_ID` with a model ID enabled for your key. The client-facing name `hermes-agent` below is not the upstream model ID.

```sh
kubectl apply -f /private/path/04-secret.yaml
kubectl apply -f operator/hermes/05-definition.yaml
kubectl apply -f operator/hermes/06-instance.yaml
kubectl -n agentrally-hermes wait agentinstance/hermes --for=condition=Ready --timeout=15m
```

## Verify

In one terminal, forward the API on localhost:

```sh
pod=$(kubectl -n agentrally-hermes get agentinstance hermes -o jsonpath='{.status.podName}')
kubectl -n agentrally-hermes port-forward "pod/$pod" 8642:8642
```

In another terminal, check health and authenticated model discovery. Neither request runs inference.

```sh
curl -fsS http://127.0.0.1:8642/health
api_key=$(kubectl -n agentrally-hermes get secret hermes-credentials -o jsonpath='{.data.API_SERVER_KEY}' | base64 -d)
curl -fsS http://127.0.0.1:8642/v1/models -H "Authorization: Bearer $api_key"
```

Optionally send a real request. This requires provider access and can incur model charges:

```sh
curl -fsS http://127.0.0.1:8642/v1/chat/completions \
  -H "Authorization: Bearer $api_key" -H 'Content-Type: application/json' \
  -d '{"model":"hermes-agent","messages":[{"role":"user","content":"Reply with hello."}]}'
unset api_key
```

See the [versioned Hermes API guide](https://github.com/NousResearch/hermes-agent/blob/v0.23.6/website/docs/user-guide/features/api-server.md) for additional endpoints.

## Retain or remove state

`/opt/data` is an exclusive, externally managed PVC. It retains Hermes configuration and sessions across Pod replacement. Treat its contents and backups as sensitive. Retained files do not guarantee an interrupted model turn will resume.

To stop the workload **without deleting its data**, delete the Instance and then its Definition. Keep the Group and PVC for reuse.

```sh
kubectl delete -f operator/hermes/06-instance.yaml --wait=true
kubectl delete -f operator/hermes/05-definition.yaml
```

For **permanent cleanup only**, back up any needed data first. The following removes the workspace, credentials and Group:

```sh
kubectl delete -f operator/hermes/03-workspace.yaml -f operator/hermes/02-serviceaccount.yaml
kubectl -n agentrally-hermes delete secret hermes-credentials
kubectl delete -f operator/hermes/01-group.yaml --cascade=background
```
