---
title: Certificate Discovery
excerpt: Discover and inventory certificates across public and internal sources.
deprecated: false
hidden: false
metadata:
  title: Certificate Discovery
  description: Learn how to configure, run, and troubleshoot certificate discovery in Akeyless.
  robots: index
---
Certificate Discovery helps you continuously locate and inventory certificates across your environments by scanning targets such as individual **IPs**, **CIDR** ranges, and **DNS** names. You can configure discovery to probe specific ports or port ranges, enabling coverage for both standard and custom TLS deployments.

When a certificate is found, Akeyless automatically creates a corresponding certificate record with all available metadata, including where it was discovered (target and endpoint details) and the certificate’s key attributes. You can also predefine expiration event settings so newly discovered certificates are immediately tracked and monitored without manual onboarding.

A Certificate Discovery that is set in the Akeyless Console, or that runs on a schedule, uses the Akeyless Gateway configuration management endpoint (`:8000`). If logs show `akeyless-api-proxy`, treat that as an internal Gateway component indicator, not as a standalone compatibility verdict.

Certificate Discovery visibility in the Akeyless Console depends on account permissions and enabled product capabilities.

## Discovery Behavior by Source Type

Certificate Discovery behavior depends on the source type:

* Public domain sources use public certificate transparency data and certificate authority logs.
* Internal domain sources are queried directly by fully qualified domain name (FQDN).
* Internal subdomains must be provided explicitly. Discovery does not infer unregistered private subdomains.
* IP and CIDR sources follow direct network-based discovery from the machine that runs the scan.

For internal and network-based sources, the machine that runs the scan must have network and DNS access to each target endpoint. A scan that is set in the Akeyless Console, or that runs on a schedule, runs on the Gateway. For a scan that is started with the CLI, see [Where the Scan Runs](#where-the-scan-runs).

## Running a Certificate Discovery with the CLI

To run a certificate discovery using the CLI, run the following command:

```shell
akeyless clm discover run \
--targets <IPs, CIDR ranges, or DNS names> \
--ports <80,8080-8085> \
--destination-path 'Discovery-Folder' \
--debug
```

Where:

* `targets`: **Required**, A comma-separated list of **IPs**, **CIDR ranges**, or **DNS names** to scan.

* `ports`: A comma-separated list of port ranges, for example `80,8080-8085`. The default value is `443`.

* `destination-path`: **Required**, The folder the certificates that were found in the scan will be saved at.

* `scope`: Optional, the kind of the targets: `cidr`, `ip-range` (a start and an end address, for example `10.0.0.1-10.0.0.20`), or `dns-list`. When it is not set, a mix of IPs, CIDR ranges, and DNS names is accepted.

* `exclude-hosts`: Optional, a comma-separated list of IP addresses, CIDR ranges, or DNS names to leave out of the scan.

* `tag`: Optional, a tag to add to every discovered certificate. To add multiple tags, use the argument multiple times: `--tag team-a` `--tag pqc-inventory`.

* `expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in 1` `--expiration-event-in 5`.

* `debug`: Optional, Enables verbose troubleshooting output. Debug details are printed with the CLI command output stream in the terminal where the command runs. Use this flag to expose per-target processing details, endpoint connection attempts, and error context that is not shown in standard output. For runtime-side context, also review Gateway container logs.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-run) section.

### Where the Scan Runs

The `clm discover run` command has no `--gateway-url` flag. By default, the scan runs from the machine that runs the CLI, so the targets must be reachable from that machine.

When the CLI sends its requests through a Gateway, the scan runs on that Gateway. The CLI does so when the `AKEYLESS_GATEWAY_URL` environment variable is set, or after `akeyless configure` is run with the `--force-gateway-routing` and `--gateway-url` flags.

### UI and CLI field mapping

Use the following mapping when translating Console fields to CLI flags:

| Console field | CLI flag |
| --- | --- |
| Sources | `--targets` |
| Ports | `--ports` |
| Target Location | `--destination-path` |

## Scheduling a Certificate Discovery with the CLI

To run a certificate discovery on a schedule, run the following command:

```shell
akeyless clm discover schedule \
--name <schedule-name> \
--targets <IPs, CIDR ranges, or DNS names> \
--ports <80,8080-8085> \
--destination-path 'Discovery-Folder' \
--frequency weekly \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

Where:

* `name`: **Required**, the name of the scheduled discovery.

* `frequency`: How often the discovery runs, at 00:00 UTC: `daily`, `weekly` (every Sunday), or `monthly` (on the 1st of the month).

* `cron-expression`: A standard cron expression in UTC, for a schedule that `frequency` does not cover. The discovery can run at most once every 24 hours. Use either `frequency` or `cron-expression`, not both.

* `gateway-url`: The URL of the Gateway (port `8000`) that stores the schedule and runs the scan.

The `targets`, `scope`, `exclude-hosts`, `ports`, `destination-path`, and `expiration-event-in` parameters work the same way as in the `clm discover run` command. The `tag` and `debug` parameters are not available for a scheduled discovery.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-schedule) section.

## Setting a Certificate Discovery in the Akeyless Console

1. Log in to the Akeyless Console, and go to **Discovery & Migration**, then **New**, then **Certificate Discovery**.
2. Define a Name for the certificate discovery, and specify the **Target Location** as a path to the virtual folder where you want the scanned certificates to be saved in. If the folder does not exist, it will be created together with the scanned certificates.
3. Add the **Sources** of the scan, such as: **IPs**, **CIDR ranges**, or **DNS names**
4. Add the relevant ports, the default value is `443`.
5. Press **Finish**.

## Run the Certificate Discovery

To run the discovery, select the discovery item and choose **Action Menu**, then **Start Scan**. If the scan completes successfully, a new folder will appear under **Items** containing all the certificates that were found.

## Find Certificates That Are Not Quantum Ready

An inventory of the certificates in use is the first step of a move to post-quantum cryptography (PQC). Certificate Discovery shows which certificates still use a classical algorithm, such as RSA or ECDSA, and where they are installed.

Every discovered certificate item records the public key algorithm, the key size, and the signature algorithm of each certificate in its chain. To read these values for the leaf certificate, run:

```shell
akeyless describe-item \
--name '/Discovery-Folder/<certificate-name>' \
--json \
--jq-expression '.item_general_info.certificate_chain_info.certificate_chain[0] | {public_key_algorithm_name, key_size, signature_algorithm_name}'
```

A `public_key_algorithm_name` of `RSA` or `ECDSA` means that the certificate uses a classical key. A certificate with a post-quantum key shows `ML-DSA`.

Identity Security Intelligence (ISI) flags certificates that are [Not Quantum Ready](https://docs.akeyless.io/docs/certificate-policies). To replace them with certificates that use an ML-DSA key, see [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

## Troubleshooting Certificate Discovery

Use the following checks when discovery results are incomplete or unclear:

1. Confirm deployment type. Verify that the Akeyless Gateway has the configuration management endpoint (`:8000`) available.
2. Confirm the network path from the machine that runs the scan. For a scan that is set in the Akeyless Console, or that runs on a schedule, discovery traffic originates from the gateway container, not from the local client session. For a scan that is started with `akeyless clm discover run`, see [Where the Scan Runs](#where-the-scan-runs).
3. Interpret `akeyless-api-proxy` version lines in logs as component-level information. Those lines alone do not indicate that the deployment is unsupported for discovery.
4. Check discovery and migration logs in the gateway Docker container:

  ```shell
  # 1) Identify the Gateway container
  docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"

  # 2) Review runtime logs from the container
  docker logs <gateway-container-name> --tail 500

  # 3) Follow live logs while running a discovery job
  docker logs -f <gateway-container-name>

  # 4) Search for discovery and migration-related entries from inside the container
  docker exec -it <gateway-container-name> sh -lc "grep -RinE 'discovery|migration|certificate-discovery|error|failed' /var/akeyless 2>/dev/null | tail -n 200"
  ```

  Focus on timestamp alignment between command execution and log entries, then capture relevant error lines for triage.
5. Run discovery with debug output:

  ```shell
  akeyless clm discover run \
  --targets <IPs, CIDR ranges, or DNS names> \
  --ports <80,8080-8085> \
  --destination-path '<target-location>' \
  --debug
  ```

  Use debug mode to correlate CLI output with Gateway log timestamps and isolate whether failures come from DNS resolution, network connectivity, TLS handshake, or scan target processing.

1. Interpret the discovery output counters. The CLI reports: `Certificate discovery successfully finished. X new certificates, Y updated certificates, Z hosts, W failed`. Each counter represents:
    * **X (new)**: Newly discovered certificates that were created in Akeyless
    * **Y (updated)**: Existing certificates that were found again and updated with new scan data
    * **Z (hosts)**: Total number of targets that were scanned
    * **W (failed)**: Targets that failed during processing. This does not indicate certificate import failures, but rather targets where the scan itself failed (DNS resolution, network connectivity, TLS errors, or timeout).
2. {#ai-insights-alt} Use [AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight) in the [Active Directory migration flow](https://docs.akeyless.io/docs/gateway-automatic-migration) when local file system certificate discovery is required for internal processes that are not reachable over the network. AI Insights enables natural-language assisted discovery and can help identify certificates on systems without direct network access by leveraging the `--ai-certificate-discovery` flag during migration configuration.

> ℹ️ **Note:** Discovery and migration logs are currently written inside the gateway container.
