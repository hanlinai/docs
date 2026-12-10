---
description: Instructions for an agent that onboards a GPU server for a miner with the Miner Key, including the portal API reference.
---

# Onboard with an agent

This page tells an agent how to onboard a GPU server for a miner with the Miner Key (shown in the portal as **Gateway key**). It is intended for agents, and for miners who want to know what an agent does on their behalf.

Raw link for agents: `https://raw.githubusercontent.com/hanlinai/docs/main/providers/onboarding/onboard-with-an-agent.md`

## Concepts

* The miner onboards a **server**. A server can run several workers, for example with some DeepSeek layouts.
* Sibling workers appear only after the first worker is verified. The server is **done** when every current worker of the server is active (`provisioned`).
* Worker IDs are outputs. Read them from a response. Never choose or invent one.
* The miner does not choose the model. The script registers the SSH endpoint only, and Engy deploys the default model for the server's GPU configuration. See [Supported models](../overview/supported-models.md#model-per-gpu-configuration).
* The script currently onboards preferred hardware only: 8 B200 or 8 B300 GPUs, with enough model disk (see [Requirements](../overview/requirements.md#hardware)). A TEE host (Intel TDX or AMD SEV-SNP) with other GPUs is refused at preflight. For a TEE host, follow [Prepare a TEE host](../tee-workers/prepare-a-tee-host.md) instead.

## Inputs

Ask the miner for these before you start:

| Input | Details |
| --- | --- |
| Miner Key | The key that starts with `mk-`, shown in the portal as **Gateway key** (`/dashboard/key`). Set it as `ENGY_MINER_KEY`. |
| Root access | Root, or `sudo`, on the GPU server. |

Optional: `HF_TOKEN` for gated Hugging Face weights, and `ENGY_PROVIDER_URL` (default `https://provider.engy.ai`).

## Safety rules

* Never print the Miner Key. Never commit it, write it to a log, or put it in a file in a repository.
* Never delete a server or worker unless the miner asked you to.
* Do not run the script on a machine that serves other workloads without the miner's consent. The script can install Docker and the NVIDIA container toolkit, and it starts a container that uses all GPUs.
* Do not restart, rebuild, or replace the Engy container while the server is onboarding or returning. Engy loses the machine, and the deploy fails. See [Recover a server](#recover-a-server).
* Do not add SSH keys to the Engy container, and do not log in to it. Engy records keys that are not its own and unexpected logins. To diagnose, use the API, `docker compose -p engy logs`, and `nvidia-smi` on the host.
* When this page does not cover a situation, stop and report it to the miner.

## Procedure

1. Download the script and check its checksum:

   ```bash
   curl -fsSLO https://provider.engy.ai/engy-onboard.sh
   curl -fsSLO https://provider.engy.ai/engy-onboard.sh.sha256
   sha256sum -c engy-onboard.sh.sha256
   ```

2. Check the server without changing it:

   ```bash
   ENGY_MINER_KEY="$ENGY_MINER_KEY" sh engy-onboard.sh --preflight-only
   ```

3. Run the script, as root:

   ```bash
   sh engy-onboard.sh --json
   ```

4. Read the summary. Poll the server until it is done. See [Polling](#polling).

### Script options

| Option | Default | Purpose |
| --- | --- | --- |
| `--ssh-port <n>` | `2222` | The host port that maps to the container's SSH port. Engy must reach it from the internet. |
| `--ssh-host <host>` | recorded IP | Address Engy uses for SSH, if it differs from the address the server registered from. |
| `--data-dir <dir>` | `/data/engy` | Persistent directory for the runtime state and the model weights. Use an absolute path. |
| `--shm-size <size>` | half of RAM, up to `64g` | Shared memory for the container, such as `64g`. |
| `--json` | off | Print machine-readable output. |
| `--preflight-only` | off | Check the server and exit without starting anything. |

The script accepts `--model` and `--switch-model` from earlier versions, and ignores them with a warning.

| Environment variable | Purpose |
| --- | --- |
| `ENGY_MINER_KEY` | Required. The Miner Key. |
| `ENGY_PROVIDER_URL` | Optional. Default `https://provider.engy.ai`. |
| `HF_TOKEN` | Optional. A Hugging Face token for gated weights. |

The script is safe to run again. When the server is onboarding or live, it refreshes the summary and does nothing new. Do not rerun it to poll. When the first worker is `failed`, a rerun registers the endpoint again, which re-runs onboarding without checking the reason. Rerun it only after the cause is corrected. See [Failed workers](#failed-workers).

### Summary

With `--json`, the script prints one JSON object:

| Field | Meaning |
| --- | --- |
| `server_id` | The server's ID. |
| `state` | The server's state. See [States](#states). |
| `model` | The model of the server's first worker, which Engy picked. |
| `ssh_host`, `ssh_port` | The SSH endpoint that Engy uses. |
| `done` | `true` when every current worker is `provisioned`, at the time the script ran. The server detail does not have this field. |
| `workers` | One entry per current worker: `slot`, `worker_id`, `model`, `provisioning`. |
| `status_url` | The API URL for this server. See `GET /api/portal/servers/<serverId>`. |

## Polling

Call `GET /api/portal/servers/<serverId>` (the `status_url` from the summary) every 60 seconds. Do not poll by rerunning the script. The response has no `done` field. Check `server.workers` instead:

* The server is done when `workers` is not empty and every `workers[].provisioning` is `provisioned`.
* Stop when any worker's `provisioning` is `failed`. Read its reason with `GET /api/portal/tee-workers/<workerId>`, because the server's `events` cover only the first worker. See [Failed workers](#failed-workers).
* Stop when the miner tells you to stop.

Typical durations, which are not guaranteed:

* Engy verifies the machine in minutes.
* Serving setup, which includes the weight download and compile, takes one to several hours, depending on the model.

Sibling workers appear after the first worker is verified. A server with one worker in `provisioned` is not done until its sibling workers are also `provisioned`.

## States

The server's `state` follows its first worker while onboarding runs. After the worker is `provisioned`, it shows the worker's routing state. For the routing states, see [Worker states](../operations/worker-states.md).

| Worker state | Meaning | Your action |
| --- | --- | --- |
| `booted` | The server registered. | The script starts the container and registers the endpoint. |
| `declared` | The endpoint is registered, and Engy picked the model. | Wait. |
| `reachable`, `verifying` | Engy is verifying the machine. | Wait. |
| `verified` | The machine passed verification. | Wait. |
| `starting` | Engy is setting up serving. | Wait. |
| `awaiting_verification`, `awaiting_review` | Engy is reviewing the worker. | Wait. |
| `provisioned` | The worker is active. | None. |
| `failed` | Onboarding failed. The `reason` explains why. | See [Failed workers](#failed-workers). |
| `superseded` | Engy deployed a new model on the same server and replaced this worker. | None. |
| `deleted` | The worker was deleted. | None. |

## API reference

Every route below except self-register, which takes the key in the body, accepts `Authorization: Bearer mk-...`. Key claim, key rotation (`POST /api/portal/key`), and sign-in accept a wallet signature only.

All routes use `https://provider.engy.ai` as the base URL (or `ENGY_PROVIDER_URL`). Send JSON bodies with `Content-Type: application/json`.

Errors common to all routes except self-register:

| Status | Body | Meaning |
| --- | --- | --- |
| `401` | `{"error":"login required"}` | The key is wrong, rotated, revoked, or the miner is banned. |
| `404` | `{"error":"no such worker"}` or `{"error":"no such server"}` | The ID does not exist, or it belongs to another miner. |

### Self-register

`POST /api/portal/self-register`. The worker container calls this on boot. The script does it for you, so call it only if you run the image yourself. It sends the Miner Key in the body, not in a header.

Request fields: `hardware_sig` (required), `miner_key` (required), `gpu_model`, `gpu_count`, `gpu_ids`, `model`, `caps`.

Response `200` (existing server) or `201` (new server): `{"ok": true, "worker_id", "model", "created", "workers": [...]}`.

Errors: `400` for a missing `hardware_sig` or an unknown client address, `401` for a missing `miner_key`, `403` when the key is refused.

### List servers

`GET /api/portal/servers`

```bash
curl -s -H "Authorization: Bearer $ENGY_MINER_KEY" https://provider.engy.ai/api/portal/servers
```

Response: `{"servers": [...], "epoch": {"index": n}}`. Each server has `serverId`, `legacy`, `ip`, `gpu` (`model`, `count`), `provisioning`, `reason`, `state`, `registered`, `updatedAt`, `sshHost`, `sshPort`, and `workers`. Each worker has `workerId`, `model`, `status`, `live`, `metrics`, `slot`, `gpus`, `servePort`, and `provisioning`.

### Get a server

`GET /api/portal/servers/<serverId>`

Response: `{"server": {...}, "events": [...]}`. The `server` object has the fields above. `events` is the timeline of the server's first worker, oldest first. Each event has `from`, `to`, `actor`, `reason`, and `createdAt`.

Errors: `404` `{"error":"no such server"}`.

### Get a worker

`GET /api/portal/tee-workers/<workerId>`

Response: `{"worker": {...}, "events": [...]}`. The `worker` object has `workerId`, `model`, `sshHost`, `sshPort`, `gpuModel`, `gpuCount`, `gpuIds`, `provisioning`, `reason`, `createdAt`, `updatedAt`, and `retryable`. The GPU fields are what the server reported when it booted.

### Take a server offline or bring it back

`GET` / `POST /api/portal/servers/<serverId>/availability`. Before any maintenance that stops the server (container restart, reboot, driver or hardware change), take it offline and wait for `safeToStop`. Bring it back afterwards. From epoch 26, a server that goes away without this, or stops before `safeToStop`, loses 6 hours of pool uptime per violation (one day for violations before 2026-12-10). See [Take a server offline](../operations/take-a-server-offline.md) for the procedure, the states, and the full reference.

### Register or change the endpoint

`POST /api/portal/servers/<serverId>/endpoint`

Request:

```json
{"ssh_host": "203.0.113.10", "ssh_port": 2222}
```

`ssh_port` (1 to 65535) is required. `ssh_host` is optional and defaults to the address the server registered from. Do not send a model: Engy picks the default model for the server's GPU configuration, and ignores a `model` field. The script calls this for you.

This call does not change the server's availability. An `offline` server stays offline: to bring it back, see [Recover a server](#recover-a-server).

`POST /api/portal/tee-workers/<workerId>/endpoint` is the older, worker-scoped form of this call. It still works and acts on the worker's server, but use the server route.

What the call does depends on the state of the server's first worker:

| State | Effect | Response |
| --- | --- | --- |
| `booted` | Registers the endpoint and starts onboarding with the default model. | `{"ok": true, "worker_id": "...", "worker_ids": [...], "provisioning": "declared"}` |
| `failed` | Registers the endpoint and runs onboarding again with the default model. | The same as for `booted` |
| Any other current state, such as `declared`, `verifying`, or `provisioned` | Moves the endpoint only. The workers, the model, and the state stay the same. | `{"ok": true, "worker_id": "...", "endpoint_updated": true}` |

Errors:

| Status | Meaning |
| --- | --- |
| `400` | `ssh_port` is invalid, or no address is recorded and `ssh_host` is missing. |
| `404` | The key does not own a server with this ID. |
| `409` | A conflict. For example, the server was rejected (`code: "server_rejected"`), the SSH endpoint belongs to another live server, or the server changed during the call. |
| `422` | The server has not reported its GPUs, so Engy cannot pick a model: `{"code": "no_default_model", "error": "no default model for <hardware>"}`. |

### Retry (removed)

`POST /api/portal/tee-workers/<workerId>/retry` is removed and answers `410` `{"code": "removed"}`. To re-run a failed onboarding, call the endpoint route again. To bring back an `offline` server, see [Recover a server](#recover-a-server).

### Delete

`POST /api/portal/tee-workers/<workerId>/delete`

Response: `{"ok": true, "worker_id": "...", "provisioning": "deleted"}`. Deleting a server's first worker deletes the whole server. A worker that is already deleted returns the same response.

Errors: `409` when the worker, or a sibling worker of the server, is `provisioned`. Delete only when the miner asked.

## Failures

| Exit code | Meaning | What to do |
| --- | --- | --- |
| `0` | Success. | Read the summary. |
| `2` | Bad input, such as a missing or malformed Miner Key, or an invalid option. | Fix the input, and rerun. |
| `3` | Preflight failed. The message names the check: root access, GPUs and NVIDIA driver (580 or later), verification policy (preferred hardware and its model-disk NVMe tier), free disk space, SSH port in use, reachability of the gateway and the provider, or `python3`. | Report it to the miner. Fix only what the miner approves. |
| `4` | Docker or the worker container failed. | Read the Docker output. Check `docker compose -p engy logs`. |
| `5` | A provider API call failed. | Check the Miner Key and the network, and rerun. |
| `6` | The endpoint was refused: `422` means that the server has not reported its GPUs, and `409` means a conflict, such as a rejected server or an SSH endpoint that belongs to another server. | Report the message to the miner. |

In your own `curl` calls, `-H "Authorization: Bearer $ENGY_MINER_KEY"` is acceptable. Do not echo the value.

### Failed workers

A worker in `failed` shows its `reason` in `GET /api/portal/tee-workers/<workerId>`: the `reason` field and the worker's `events`. After you or the miner correct the cause, re-run onboarding: run the script again, or call the endpoint route again. Both register the endpoint again, which re-runs onboarding with the default model. Reasons you can correct:

* The SSH port is not reachable from the internet. Open it, or pass a different `--ssh-port`, and then run the script again.
* `health check: unreachable after 3 consecutive probes`. Restore SSH access on the registered port, and then run the script again.

If the reason points to anything else, such as an internal error or a hardware mismatch, stop and report it to the miner. For the miner-side flow, see [Manage workers](../operations/manage-workers.md) and [Troubleshooting](../operations/troubleshooting.md).

A failed worker is shown as `revoked` in the worker list. Rebooting the machine or running self-register again does not bring it back. Re-running onboarding does, as above, or bringing the server back does, as below.

### Recover a server

Recovery is per server. Read `GET /api/portal/servers/<serverId>/availability` first.

* **`online`, worker `failed`:** correct the cause, then re-run onboarding (see [Failed workers](#failed-workers)).
* **`offline`:** this includes a server that Engy parked after two failed deploys in a row (`reason` starts with `deploy failed 2 times in a row`). Make sure that the Engy container is running and that SSH on the registered port accepts Engy's key. If the SSH port changed, register the new one with the endpoint route. Then bring the server back with `{"action": "online"}` (see [Take a server offline or bring it back](#take-a-server-offline-or-bring-it-back)). Engy redeploys every worker that is not serving, and re-runs onboarding for a failed or revoked first worker. Poll until `availability` is `online`. If the redeploy fails twice more, the server goes `offline` again with the same reason: read it, fix the cause, and bring it back again.
* **`returning`:** wait, and poll. A server that stays unreachable over SSH for 6 hours while returning is `rejected`.
* **`rejected`:** onboard the server again.

Engy does not health-check an `offline` server, so a server that is offline is not failed for being unreachable. When the machine is needed for something else (for example, a rental that removes the Engy container), take the server offline first and wait for `safeToStop`. Bring it back only after the Engy container is running again and reachable. Bringing it back too early makes the redeploy fail.
