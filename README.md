# Ragnerock K8s

This repository contains kubernetes deployment resources for Ragnerock on-prem

Currently, we only support using Helm to install the application.

## Getting Started

### Prerequisites

In order to install Ragnerock, you'll need the following

- Gemini API key
- Mistral API key
- Cloudflare API token (optional)
- Cloudflare account ID (optional)
- An S3, GCS, or Azure bucket
- A postgres database with the `vector` and `uuid-ossp` extensions installed
- A Ragnerock License (Provided by Ragnerock)
- A Ragnerock service account dockerconfig (Provided by Ragnerock)

The Gemini and Mistral API keys are required for base operation, while thie Cloudflare settings are required for the web-scrape data ingestion feature. If you do not intend to use this feature, you can leave out those settings.

In this example we will be referencing those values with `$GEMINI_API_KEY`, `$MISTRAL_API_KEY`, `$CLOUDFLARE_API_TOKEN`, and `$CLOUDFLARE_ACCOUNT_ID`

### Optional Resources

If you would prefer to use an in-cluster database or bucket, see the supporting manifests conatined in our `charts/examples/minimal` directory (`pgvector` for the database and `cloudserver` for the bucket). Applying those supporting manifests will bring up the resources as well as perform the initial setup required.

> NOTE: Ragnerock does not guarantee anything regarding the usage of these in-cluster resources, they are for example purposes and are not production-grade out of the box (e.g. cloudserver does not persist data in the event of a restart)

If your team runs Dagster and wants it to drive Ragnerock's workflow runs, see `charts/examples/external-orchestrator`, which holds the values for both charts.

### Configuration

Now that you have everything ready, copy the values file from `charts/examples/minimal/values.yaml` and place it wherever you want to store that for your deployment. Edit the values as follows:

- `database.host` -- hostname of your provisioned database
- `database.user` -- username to access your database
- `database.name` -- name of the database you will be using
- `database.password` -- password to access your database

Note that in the event you are using the pgvector manifest, the default values will connect OOTB

- `encryption.kek` -- The encryption key for your instance. DO NOT USE THE VALUE IN THE MANIFEST, instead generate your own with `python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'`

- `enpoints.HMACMasterKey` -- generate with `openssl rand -hex 22`

- `auth.secretKey` -- generate with `openssl rand -hex 22`
- `auth.accessKey` -- generate with `openssl rand -hex 22`

The chart refuses to install without `auth.secretKey` and `auth.accessKey`, and refuses the placeholder values older example files carried. `auth.secretKey` signs every session, so changing it later signs everyone out.

Set the addresses people reach your install at. Each is an absolute `https://` (or `http://`) URL:

- `api.url` -- the API, for example `https://api.example.com`
- `frontend.url` -- the app, for example `https://app.example.com`

People can connect their own AI tools (Claude, ChatGPT, Codex and others) to the Ragnerock MCP server at `<api.url>/api/mcp`, and the chart serves it by default. That needs both addresses, so the chart refuses to install without them unless you set `platformMcp.enabled: false`. See [Outside AI tools](#outside-ai-tools-the-ragnerock-mcp-server) below.

Choose an identifier for your deployment, generally `ragnerock` is acceptable but you may wish to change it to a different value depending on your situation

- `config.environmentIdentifier` -- whatever idenfifier you decide on

If you wish to configure OTEL for monitoring your deployment, set the following configuration

- `otel.enabled` -- set to `true` to enable logs/metrics/traces
- `otel.exporterEndpoint` -- your OTEL collector instance, for example, with self-hosted Grafana (single-container with a `lgtm` DNS entry) you would use `http://lgtm:4318`
- `otel.exporterInsecure` -- only set to `true` if you're using something like self-hosted Grafana
- `otel.exporterProtocol` -- protocol to send traces/metrics/logs with
- `otel.authHeader` -- if you are not using an unsecured (i.e. locally deployed dev instance) OTEL collector, set this to `Authorization=Basic%20<your auth token>`

You'll also have to confiugre your API and frontend services to ensure they can properly talk to each other

- `api.service.type` -- the k8s service type to deploy for the API, most likely `LoadBalancer` or `NodePort`
- `api.url` -- the externally accessible URL the API will live behind, e.g. `https://api-dev.ragnerock.com`
- `frontend.service.type` -- the k8s service type to deploy for the frontend, most likely `LoadBalancer` or `NodePort`
- `frontend.url` -- the externally accessible URL the frontend will live behind, e.g. `https://app-dev.ragnerock.com`

>> NOTE: If you are using http to access the ragnerock services then set api.protocol and frontend.protocl to `http`

Add your LLM API keys

- `llm.geminiApiKey` -- API key for the default Gemini agent/image summarization
- `llm.mistralApiKey` -- API key for Mistral (used for OCR and image processing)

You'll then need to configure Cloudflare if you are using the web scrape data ingestion feature of Ragnerock. If not, set these following values to `not_implemented` (or any other placeholder value you desire)

- `cloudflare.apiToken` -- API token with the `Account.Browser Rendering` permissions granted
- `cloudflare.accountId` -- ID of the Cloudflare account associated with the API token

Finally configure your license

- `license` -- The License provided by Ragnerock

#### Limiting where the data-ingestor can connect (optional)

The data-ingestor opens connections to hosts your users pick: the databases behind SQL sources, S3-compatible endpoints, and files linked from scraped pages. It refuses private addresses unless they're listed in `ingest.privateEgressAllowlist`, with one exception: `ingest.sqlAllowPrivateHosts` (on by default) lets SQL sources reach databases on any private address, since that's where a self-hosted install's databases usually are. Set it to `false` if your users should only reach the hosts you list. If your cluster's CNI enforces NetworkPolicy, you can have Kubernetes refuse private addresses too:

- `dataIngestor.networkPolicy.enabled` -- set to `true` to create the policy. The pods can then reach DNS, the other pods of this release, and public addresses, but not private, CGNAT or link-local ones. While `ingest.sqlAllowPrivateHosts` is on, only link-local addresses are refused
- `dataIngestor.networkPolicy.allowedPrivateCidrs` -- private ranges it still needs, for example a database on a private address. Add the same host to `ingest.privateEgressAllowlist`
- `dataIngestor.networkPolicy.extraEgress` -- extra egress rules for dependencies that live in the cluster but outside this release, such as the example `cloudserver` bucket or an OpenTelemetry collector in another namespace. Add these before turning the policy on, or ingest runs won't be able to write their results

### Deployment

First deploy your imagePullSecret:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: ragnerock-image-pull-secret
  namespace: default
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <YOUR RAGNEROCK PROVIDED SERVICE ACCOUNT DOCKERCONFIG>
EOF
```

Now that you have configured your values (we will assume they live at `./values.yaml` for this example) and configured your image pull secret, you can deploy Ragnerock to your cluster with

```
helm repo add ragnerock https://ragnerock.github.io/ragnerock-k8s
helm upgrade --install ragnerock ragnerock/ragnerock --values ./values.yaml
```

After installation you will see the URLs for each Ragnerock service printed as well as the externally accessible URLs to access the application

### First-time Setup

Now that you have deployed Ragnerock, investigate the API logs and look for the following log line:

```
============================================================
INITIAL ADMIN CREDENTIALS \u2014 RECORD THESE NOW
============================================================
email:    admin@localhost.local
password: <your admin password>
    
Login with the admin credentials to finish setting up\n  your system. You will be prompted to set a new password\n  on first login. This message will not be shown again.
============================================================
```

Login to your Ragnerock instance with the admin credentials provided. You will then be prompted to change the admin password and subsequently redirected to the application

**Bring Your Own AI (BYOAI)**

If you want to use a different AI provider from the default Gemini, click on the profile on the bottom left and select `Settings` from the menu that appears. From within the settings page, click on `AI Providers` from the integrations menu to bring up the BYOAI configuration screen. Click on `Add Provider` and fill out the configuration modal with your AI provider information. You can explicitly test a configuration with the `Test Configuration` button, however tests will run as part of the provider creation as well once you click on `Create Configuration`. Once the configuration has been created, click on the `...` to the right of your configuration and select `Activate` to make this your default AI provider.

**Bring Your Own Database (BYODB)**

If you want to store your non-application (e.g. job statuses, configurations) data in a separate database from Ragnerock, click on the profile button on the bottom left and select `Settings` from the menu that appears. From within the settings page, click on `Databases` under the interations menu to bring up the BYODB configuration screen. Fill out the configuration modal and click on `Create Configuration` to create your database configuration. After doing so, click on the `Initialize` button next to your configuration to initialize the database schema that is required by Ragnerock. After this has completed, click on the `...` to the right of your configuration and select `Activate` to make this your default database provider.

**Bring Your Own Blob Storage**

To configure the location which Ragnerock will store raw document files, click on the profile button on the bottom left and select `Settings` from the menu that appears. From within the settings page, click on `Storage` under the integrations menu to bring up the BYOBS configuration screen. Click on `Add Storage` to bring up the configuration modal. Configure your blob storage as desired (GCP bucket, S3, or Azure blob storage) and click on `Create Configuration`. Once the configuration has been created, click on the `Validate` button to the right of your configuration to setup the bucket and validate the configuration. Finally, clickj on the `...` to the right of your configuration and select `Activate` to begin using the blob storage provider.

## Outside AI tools: the Ragnerock MCP server

People connect their own AI tools to Ragnerock through one MCP server at `<api.url>/api/mcp`. A tool acts as the person who connected it, with their permissions. Each person finds the address and copy-ready setup under Settings → Connect an outside AI tool, and each organization's administrators can turn connections off under Settings → Connections → Outside AI tools.

The chart serves the server unless `platformMcp.enabled` is `false`. While it is on:

- `api.url` and `frontend.url` must both be set to absolute URLs, or the chart refuses to render. `api.url` is the address tools connect to and the issuer their sign-in is bound to, so give the address people actually use, exactly as they'll type it.
- Whatever fronts the API must route `/api/mcp`, `/.well-known/*` and `/api/oauth/*` on the API's host to the API, and `/oauth/authorize` on the app's host to the frontend.
- It must not buffer server-sent events, and must let a response run for at least 240 seconds. Long tool calls stream progress while they wait.

Tools that can't sign in (or installs that don't want sign-in, `platformMcp.oauthEnabled: false`) connect with a personal API token in the `Authorization` header instead.

### Upgrading to a chart that serves the Ragnerock MCP server

Earlier charts left the server off. From chart 1.10.0 it is on by default, and the chart refuses to render until `api.url` and `frontend.url` are set. Before you upgrade, either set both addresses and check your ingress routes the paths above, or set `platformMcp.enabled: false` to keep the server off.

## Upgrading from a chart that ran the Cloud Tasks emulator

Earlier chart releases queued background work in an in-cluster Cloud Tasks emulator, which kept every task in memory, and fired the maintenance routes from a nightly CronJob. This release replaces both. Background work is now queued in tables in your Postgres database and delivered by a new `queue-service` Deployment. queue-service also fires the maintenance routes, each on its own schedule, and keeps ingest schedules in the database, so they survive a restart of the API. It runs two maintenance routes the CronJob never did: the audit partition upkeep and the audit export scan.

Before you upgrade, check your values file for these. The chart refuses to render while any of them is set, and names each one it finds:

- `queue.port`, `queue.replicaCount`, `queue.resources`, `queue.autoscaling`, `queue.serviceAccount`, `queue.tolerations`, `queue.affinity`, `queue.annotations`, `queue.volumes` and `queue.volumeMounts` configured the emulator and are gone. Set what you need under `queueService` instead, for the new pod. Its tolerations and affinity matter most: on a cluster whose nodes all carry taints, queue-service waits for a node until you give it the emulator's.
- `queue.publishConcurrency` and `workers.subtaskPublishConcurrency` are gone. They only applied to Cloud Tasks.
- `workers.reconcile.*` moved to `queueService.reconcile.*`.
- `maintenance.orphanCleanup.*` moved to `api.orphanCleanup.*`. Carry `dryRun` over if you set it, or the cleanup starts deleting.
- The rest of `maintenance.*` (`enabled`, `schedule`, `timeoutSeconds` and the job settings) is gone. To stop queue-service firing the maintenance routes, set `queueService.maintenanceSchedulesEnabled` to `false`. Ingest schedules still fire, and still come back after the upgrade.
- The queue names under `queue` are unchanged.

If you mirror images into your own registry (`global.image.registry`), mirror two more: `queue-service`, which is new, and `callback-delivery`, which used to run the `api` image. Until queue-service's image pulls, nothing in the background runs.

What to expect during the upgrade:

- Tasks waiting in the emulator are lost when it goes away. Upgrade while the install is quiet if you can. The job reconciler re-sends any job whose delivery was lost: one that never started within 15 minutes, one stuck partway within 45. Two kinds of task are not re-sent: a webhook retry that was waiting in the emulator, and an audit batch that was queued but not yet delivered. Neither is counted anywhere.
- Endpoint webhooks start firing. Earlier releases ran the API image in the callback-delivery Deployment, which never delivered a webhook. Callers that set a callback URL begin receiving them after this upgrade.
- The migrations run before any pod is replaced, so the queue tables exist by the time queue-service starts.
- Ingest sources with a schedule get it back within five minutes of queue-service starting. You don't need to save them again.
- queue-service holds up to 10 database connections, and 20 for the moment a rolling update runs two pods. If you set `database.maxConnections`, the chart counts them.
- The chart now creates a NetworkPolicy that lets only model-service and the data-ingestor reach queue-service's relay port. It has no effect unless your cluster's CNI enforces NetworkPolicy. Set `queueService.networkPolicy.enabled` to `false` to leave it out.
- queue-service calls the API's scheduled-run and maintenance routes without a credential, as the CronJob and the API's in-memory scheduler did before it. If you turned on `CALLBACK_AUTH_ENABLED` through `api.extraEnv`, those calls are refused, so turn it back off.

## Upgrading from a chart that ran the analysis toolkit

The `analysis-toolkit` Deployment is gone. Notebook analysis (exploring a dataframe, charts, model fits) now runs through the code tool in python-service, so nothing takes its place. On upgrade, Helm removes the Deployment, its Service and ConfigMaps, and its HorizontalPodAutoscaler and service account if you had turned those on.

The chart no longer reads `analysisToolkit.*` or `analysis.*`. Leaving them in your values file does nothing, and you can delete them. If you mirror images into your own registry, you no longer need the `analysis-toolkit` image.
