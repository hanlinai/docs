---
description: Monitor your workers, epoch performance, and rewards in the provider portal, by email, and in the network explorer.
---

# Monitor workers

This page explains how to monitor the health and earnings of your workers. It is intended for providers who operate live workers.

## Provider portal

| Page | Content |
| --- | --- |
| **Dashboard** | Workers online and active, your traffic ID, current-epoch requests, successes, timeouts, and failures per model, and a table of live workers |
| **Workers** | The **Servers** table with server, IP address, model, state, requests, success rate, latency, tokens, and registration time |
| **Rewards** | One row per epoch that earned emission, with requests, success rate, settled value, score, and emission. Score and emission are blank until the epoch closes. |
| **Gateway key** | Your gateway key status and key rotation |
| **Notifications** | Email notification settings |

## Email notifications

Engy emails you when a worker starts or stops serving, that is, when it enters or leaves the `active` state. Engy also emails you when a verified or live server fails its health check.

1. In the portal, go to **Dashboard** > **Notifications**.
2. Enter an email address, and click **add & send code**.
3. Enter the 6-digit code from the email, and click **confirm**. The code expires after 15 minutes.

You can add up to three addresses. To pause all emails, clear **send me notifications**.

Engy sends at most one email every 15 minutes. Each email summarizes the net change for each worker.

## Logs on the server

| Log | Content |
| --- | --- |
| `/var/log/engy/miner.log` | The connection to the Engy network. `ADMITTED` means that the worker connected. |
| `/var/log/engy/serve.log` | The inference engine |

## Pool status

Baseline-pool servers are checked every 5 minutes. The **Rewards** page shows only each epoch's total uptime. To see whether a server is in the pool, whether its latest check counted it as up, and if not, why, use the pool status API. You can authenticate with your gateway key (`Bearer mk-...`) on `/api/portal/...`, or with an API token (`Bearer emk_...`) on `/api/v2/miner/...`.

| Route | Content |
| --- | --- |
| `GET /api/portal/pool`, `GET /api/v2/miner/pool` | All your servers in the pool. Add `?all=1` to include servers that left the pool, and `?samples=N` to include the newest `N` checks of each server. |
| `GET /api/portal/servers/<serverId>/pool`, `GET /api/v2/miner/servers/<serverId>/pool` | One server, with its newest 12 checks (the last hour). `?samples=N` returns up to 288 (24 hours). For a server of yours that was never in the pool, the response is `{"enrolled": false, "in_pool": false}`. |

```bash
curl -sS -H "Authorization: Bearer $ENGY_MINER_KEY" https://provider.engy.ai/api/portal/servers/<serverId>/pool \
  | jq '{in_pool, server_deleted, latest, epoch}'
```

| Field | Meaning |
| --- | --- |
| `in_pool` | `true` while the server is enrolled and checked every 5 minutes. |
| `server_deleted` | `true` when the server was deleted, for example because it was registered again under a new server ID. A deleted server cannot count as up. Check the new server ID instead. |
| `counting_since` | Unix time of the server's first up check. `null` means that uptime has not started counting yet. |
| `latest` | The latest check: `at` (Unix time), `up`, `excused`, `code`, and `message`. |
| `samples` | The newest checks, newest first, with the same fields as `latest`. |
| `epoch` | The current epoch: `up_samples`, `down_samples`, `excused_samples`, and `penalty_slots` (uptime deducted by [penalties](take-a-server-offline.md#why-it-matters)), plus `provisional`, the settlement tally as of its last update. The tally is the same as on the [Epochs](https://provider.engy.ai/epochs) page. |

| `code` | Meaning | What to do |
| --- | --- | --- |
| `ok`, `ok_unprobed`, `ok_degraded`, `ok_engy_operation`, `ok_adjusted` | Up. The check counts. | Nothing. |
| `disconnected` | No worker of the server is connected to the gateway. | Check that the container is running and has outbound network access. See `/var/log/engy/miner.log`. |
| `no_workers` | The server has no current worker. It was deleted, registered again under a new server ID, or not deployed. | Look up your current server ID. If you registered the machine again, the old ID no longer counts. |
| `worker_not_serving` | A worker is connected but is not in a serving state, for example `onboarding` or `failed`. | See [Worker states](worker-states.md). |
| `probe_failed` | The worker failed Engy's liveness checks. | Check `/var/log/engy/serve.log` for errors and slow responses. |
| `ssh_unreachable` | Engy cannot reach the server over SSH. Pool servers must stay reachable. | Restore SSH access on the registered port. |
| `hardware_class_changed`, `hardware_check_failed` | The server no longer matches its hardware class, or failed the hardware check. | Contact Engy support. |
| `server_offline`, `server_returning`, `server_rejected` | The server is offline, is coming back online, or was rejected on return. | See [Take a server offline](take-a-server-offline.md). |
| `maintenance`, `model_switch` | Excused: scheduled maintenance, or a model switch in progress. The check is unpaid but does not count as down. | Nothing. |
| `maintenance_overrun` | The maintenance window ran over. | Finish the work, or take the server offline. |

A short run can still end at 0% uptime: each penalty deducts uptime (for example, 12 slots for a `fail_count` hour), and the deduction can be larger than the time the server was up.

## Network explorer

You can view network data without signing in at [provider.engy.ai](https://provider.engy.ai):

| Page | Content |
| --- | --- |
| [Epochs](https://provider.engy.ai/epochs) | The leaderboard of each epoch, including scores and failed gates |
| [Miners](https://provider.engy.ai/miners) | Requests, success rate, timeouts, and latency per registered hotkey in the current epoch, with daily totals |

## What to watch

* **Acceptance ratio**: Keep it above the model's minimum, which the epoch page shows. Timeouts and worker errors lower it.
* **Latency**: Keep the 99th percentile time per output token below the model's target, if one applies.
* **Connection**: A worker receives traffic only while it is connected. It resumes when it reconnects.
* **Pool checks**: On a baseline-pool server, check that `latest.up` in the [pool status](#pool-status) is `true`. A server can serve traffic and still be down in the pool, for example when it is not reachable over SSH.

For the scoring rules, see [Subnet 53](../overview/subnet-53.md#how-engy-scores-your-traffic).
