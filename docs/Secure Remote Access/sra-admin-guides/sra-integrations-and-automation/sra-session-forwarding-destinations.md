---
title: Session Forwarding Destinations
slug: sra-session-forwarding-destinations
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Use this page to configure terminal-session forwarding destinations for Secure Remote Access (SRA).

Terminal-based sessions (SSH, database CLI, and Kubernetes CLI flows) can forward command and output logs to external systems for monitoring, retention, and compliance workflows.

## Supported Destinations

The supported forwarding targets are:

* Splunk
* Datadog
* Logstash
* Logz.io
* Sumo Logic
* Elasticsearch
* Azure Log Analytics
* Google Chronicle
* Syslog
* stdout
* Amazon S3

This list matches the current forwarding endpoint family in the API reference.

## Configuration Surfaces

Use one of the following:

* Console path: **Manage Gateway → Remote Access → Session Recording → Session Log Forwarding**. The page has a **Log Destination** section, where these forwarding destinations are configured, and a **Recording Content** section for the session recording settings - see [SSH Session Recording Settings](https://docs.akeyless.io/docs/sra-ssh-session-recording-settings).
* CLI command family: `gateway update remote-access-session-forwarding <provider>`
* API endpoint family: `gwupdateremoteaccesssessionlogs*`

For full command flags and provider-specific payload details, see [CLI Reference - Gateway Secure Remote Access](https://docs.akeyless.io/docs/cli-reference-sra) and [API and SDK Workflows](https://docs.akeyless.io/docs/sra-api-and-sdk-workflows).

## Minimal CLI Pattern

```shell
akeyless gateway update remote-access-session-forwarding <provider>
```

Replace `<provider>` with one of the following: `splunk`, `datadog`, `logstash`, `logz-io`, `sumologic`, `elasticsearch`, `azure-analytics`, `google-chronicle`, `syslog`, `stdout`, or `aws-s3`.

For example, to forward session logs to a syslog server over TCP:

```shell
akeyless gateway update remote-access-session-forwarding syslog \
  --host <SYSLOG_HOST>:<PORT> \
  --network tcp \
  --gateway-url https://<YOUR_AKEYLESS_GW_URL>:8000
```

Use [CLI Reference - Gateway Secure Remote Access](https://docs.akeyless.io/docs/cli-reference-sra) for the flags of each provider.

## Related API Endpoints

* [Amazon S3 forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogsawss3)
* [Azure Log Analytics forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogsazureanalytics)
* [Datadog forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogsdatadog)
* [Elasticsearch forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogselasticsearch)
* [Google Chronicle forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogsgooglechronicle)
* [Logstash forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogslogstash)
* [Logz.io forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogslogzio)
* [Splunk forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogssplunk)
* [stdout forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogsstdout)
* [Sumo Logic forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogssumologic)
* [Syslog forwarding endpoint](https://docs.akeyless.io/reference/gwupdateremoteaccesssessionlogssyslog)
