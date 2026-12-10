---
description: The onboarding states of a server and the routing states of a live worker, and what each state means.
---

# Worker states

This page explains the states that a server and its worker go through. It is intended for providers who monitor their workers in the portal.

## Onboarding states

The **state** column of the **Servers** table shows the onboarding state until the worker is live:

| State | Description | Your action |
| --- | --- | --- |
| `booted` | The server registered itself after booting. | Register the endpoint. |
| `declared` | The SSH endpoint is registered, and Engy picked the model. The server is queued for verification. | None |
| `reachable` | Engy has picked up the server for verification and is connecting to it over SSH. | None |
| `verifying` | Engy is verifying the server. | None |
| `verified` | The server passed verification and is queued for deployment. | None |
| `starting` | Engy is downloading the model and starting the inference engine. | None |
| `awaiting_verification`, `awaiting_review` | Engy is reviewing the worker. | None |
| `provisioned` | Serving is up. The column now shows the worker's routing state. | None |
| `failed` | Onboarding failed, or Engy lost SSH access to the server after it was verified. The server page shows the reason. | Correct the problem, and then click **update & re-run** in the **Update endpoint** form. |
| `superseded` | Engy deployed another model on the server, and a new worker replaced this one. | None |
| `deleted` | The worker was deleted. | None |

Deleted servers are removed from the list. When Engy switches a server to another model, it retires the previous worker, and the server shows the new worker.

### Health checks

After a server is verified, Engy checks SSH access to it every 10 minutes. If 3 consecutive checks fail, the server moves to `failed` with the reason `health check: unreachable after 3 consecutive probes`, and its worker is revoked.

## Routing states

After a worker is provisioned, its routing state determines whether it receives traffic:

| State | Receives traffic | Description |
| --- | --- | --- |
| `onboarding` | No | Serving is up. Engy activates the worker when it connects to the Engy network. |
| `active` | Yes | The worker is serving user requests. |
| `degraded` | No | The worker failed the quality checks on recent requests. Engy tests it again after a waiting period and restores it when it passes. |
| `draining` | No | Engy took the worker out of routing for maintenance. Requests in progress finish, and the connection stays open. Only Engy can return the worker to `active`. You can revoke it. |
| `failed` | No | Engy took the worker down after a check or a review. Contact Engy support. |
| `revoked` | No | The worker was taken down. Rebooting or re-registering the server does not bring it back. If its server failed onboarding or the health check, correct the problem and click **update & re-run** in the **Update endpoint** form. If the server is `offline`, bring it back online instead, and Engy redeploys it. See [Recover a server](../onboarding/onboard-with-an-agent.md#recover-a-server). |

### Connection

The connection is shown separately from the state. A worker that disconnects keeps its state but receives no traffic. When it reconnects, it receives traffic again without a new test. The portal marks a worker as offline after about two minutes without a connection.

### Degraded workers

Engy checks the success rate and 99th percentile latency of live workers on consecutive blocks of 100 real requests. Errors caused by the user's request are excluded. If a worker fails three consecutive blocks, it moves to `degraded`.

After a 10-minute hold, Engy sends a test request. If the worker passes, it returns to `active`. If it fails, Engy tests it again at an increasing interval, up to about four hours.

### Revoked workers

A worker is revoked in the following cases:

* Its server failed onboarding or the SSH health check.
* It was draining and stayed disconnected for 72 hours.
* You revoke it in the portal.
* Engy switches the server to another model.
* Your provider account is suspended.

## Notifications

To receive an email when a worker starts or stops serving, or when a verified server fails its health check, see [Monitor workers](monitor-workers.md#email-notifications).
