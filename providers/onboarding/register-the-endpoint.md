---
description: Register the SSH endpoint that Engy uses to verify a booted server. Engy picks the model.
---

# Register the endpoint

This page explains how to register a server's SSH endpoint, and how to update it. It is intended for providers whose server is in the `booted` state, or whose server needs a new endpoint.

## Prerequisites

Before you begin, make sure you have:

* A server in the `booted` state. For details, see [Boot a worker](boot-a-worker.md)
* An SSH port on the server that Engy can reach from the internet

## Register the endpoint

{% stepper %}
{% step %}
### Open the server

In the portal, go to **Dashboard** > **Workers**, and click the ID of the server, or click **declare** next to it.
{% endstep %}

{% step %}
### Enter the endpoint

In the **Register endpoint** form, set the following values:

| Field | Value |
| --- | --- |
| **ssh_host** | The address at which Engy reaches the server. Enter the IP address shown on the server page, unless Engy must use a different address. |
| **ssh_port** | The external port that maps to port 22 of the container, such as `2222`. |

You do not choose the model. Engy deploys the default model for the server's GPU configuration. For the defaults, see [Supported models](../overview/supported-models.md#model-per-gpu-configuration).
{% endstep %}

{% step %}
### Submit the form

Click **register**. The server moves to the `declared` state, and Engy starts verification.
{% endstep %}
{% endstepper %}

The worker is named after the model and the server's hardware, in the form `<model>@<hardware-id>`. The hardware ID is derived from the server's GPUs, so it stays the same across reboots.

## Register with the Miner Key

The script and your agent can do this step without the browser. Send the SSH port, and optionally the SSH host, to the endpoint route with your Miner Key. For details, see [Onboard with an agent](onboard-with-an-agent.md#register-or-change-the-endpoint):

```bash
curl -s -X POST \
  -H "Authorization: Bearer $ENGY_MINER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ssh_port": 2222}' \
  https://provider.engy.ai/api/portal/servers/<server-id>/endpoint
```

Read the server ID from the server page or from `GET /api/portal/servers`. It is an output, not a value that you choose. The older route `POST /api/portal/tee-workers/<worker-id>/endpoint` still works.

A GPU configuration that is not in the table runs `qwen4-35b-a3b`. If the server has not reported its GPUs, Engy refuses the endpoint with `422` and the error `no default model for <hardware>`.

## Correct a failed registration

If onboarding fails, for example because the SSH port is not reachable, the form changes to **Update endpoint** and shows the values that you entered. Correct the problem and the values, and click **update & re-run**. Engy runs onboarding again with the default model.

## Update the endpoint of a live server

If the server's SSH address or port changes while it is onboarding or live, enter the new values in the **Update endpoint** form, and click **update endpoint**. Only the endpoint moves. The workers, the model, and the state stay the same.

## Next step

Engy verifies and activates the worker automatically. For details, see [Verification and activation](verification-and-activation.md).
