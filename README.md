# OTel Collector + New Relic Sandbox

A minimal Docker-based sandbox for experimenting with the OpenTelemetry Collector and New Relic.

> **Disclaimer:** This project is provided for testing and experimentation purposes only. It is not officially supported and comes with no guarantees. Use at your own risk. Drop your log files in, customise the collector config, and start exploring how the OTel transform processor works before deploying to your cluster.

## Getting Started

### Prerequisites

- Docker and Docker Compose
- A New Relic account and license key

### Setup

1. Copy the environment file and add your license key:

   ```bash
   cp .env.example .env
   ```

2. Copy the example collector config:

   ```bash
   cp otel-collector-config.example.yaml otel-collector-config.yaml
   ```

3. Add your log files to the `logs/` directory in containerd format (see [Log file format](#log-file-format)).

4. Start the collector:

   ```bash
   docker compose up
   ```

The collector will pick up your config and start processing logs immediately. The `debug` exporter prints parsed records to stdout so you can verify your config before checking New Relic.

## Directory Structure

```text
.
├── otel-collector-config.example.yaml   # Starting point — copy to otel-collector-config.yaml
├── otel-collector-config.yaml           # Your working config (gitignored)
├── docker-compose.yml
├── .env.example                         # Copy to .env and fill in your license key
└── logs/                                # Drop log files here (gitignored)
```

## Environment Variables

| Variable                | Description                |
|-------------------------|----------------------------|
| `NEW_RELIC_LICENSE_KEY` | Your New Relic license key |

## Log file format

Log files must use the containerd format so the `container-parser` operator can process them:

```text
2026-01-01T00:00:00.000000000Z stdout F {"message":"...","trace_id":"...","span_id":"...",...}
```

## Local vs Kubernetes behaviour

In a Kubernetes cluster the `container` operator automatically detects the container runtime format from the pod log path (`/var/log/pods/*/*/*.log`), expands the JSON log body into individual OTLP attributes, and sets the log body to the actual message text.

Locally, format detection fails because the file path doesn't match the expected k8s pattern. The example config includes a `transform/local` processor to replicate this behaviour — remove it when deploying to your cluster:

```yaml
# LOCAL TESTING ONLY — remove when deploying to k8s
transform/local:
  log_statements:
    - context: log
      statements:
        - merge_maps(attributes, ParseJSON(body), "upsert")
        - set(body, attributes["message"])
```

Add your own processors after `transform/local` in the pipeline to customise attribute mapping, filtering, or anything else you want to test.

## Resources

- [OpenTelemetry Collector documentation](https://opentelemetry.io/docs/collector/)
- [OpenTelemetry Transformation Language (OTTL)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
- [New Relic OTLP endpoint documentation](https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp/)
