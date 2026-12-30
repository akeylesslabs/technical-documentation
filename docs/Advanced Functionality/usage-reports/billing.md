---
title: Billing
excerpt: ''
deprecated: true
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Akeyless offers two plans: **Free** and **Enterprise**. Free has fixed limits. Enterprise is tailored to the quantities you purchase for each product. Current plan details are on the [Akeyless pricing page](https://www.akeyless.io/pricing/).

This page covers plans, what counts toward your bill, and where to find billing in the Console. To monitor consumption, see [Usage Reports](https://docs.akeyless.io/docs/usage-reports).

## Plans

### Free plan limits

| Product | Included in Free | Enterprise only |
| --- | --- | --- |
| Secrets Management | 5 clients; 500 static, 5 dynamic and 5 rotated secrets; 3 targets; 1 OIDC app; 1 SSH and 1 PKI certificate issuer; 1 encryption key | HSM integration |
| Multi-Vault Governance | 5 clients; 1 Universal Secrets Connector; 1 encryption key | |
| Certificate Lifecycle Management | 5 managed certificates; 1 certificate issuer; 1 CA integration | Auto-renewal, provisioning, discovery, ACME, encryption keys, HSM integration |
| Encryption and KMS | 1,000 transactions per day; 5 encryption keys; limited encryption operations | Multi-cloud KMS, tokenization, code signing, KMIP and TDE, HSM integration |
| Modern PAM (Secure Remote Access) | 5 users; 5 static, 5 dynamic and 5 rotated secrets; 3 targets; 1 SSH and 1 PKI certificate issuer; session management | Session recordings, desktop application, encryption keys |
| Password Manager | 3 users; 50 passwords | Gateway clusters |
| SecretlessAI™ | 5 AI agent clients; 100 session opens per client per day; 3 targets | |
| Agentic Runtime Authority | 5 AI agent clients; 100 session opens per client per day | Intent-based policies, runtime reporting dashboard, database, cloud and server targets |

Across products, the Free plan also has these limits:

- One Gateway cluster (not included for Password Manager).
- Log and event forwarding and Zero Knowledge mode are not included.
- SAML, OIDC and LDAP authentication, Universal Identity™ and certificate-based authentication are not included.

### Enterprise plan

Enterprise unlocks the capabilities above, with quotas set by your agreement. To get a quote, select **Talk to an Expert** on the [pricing page](https://www.akeyless.io/pricing/).

### Support tiers

Support is defined by the support tier in your agreement. The [Service Level Agreement](https://www.akeyless.io/service-level-agreement/) has the full terms.

| | Silver | Gold | Platinum |
| --- | --- | --- | --- |
| Support hours | Best effort | 24×7 | 24×7 |
| Severity 1 response time | Best effort | 2 hours | 30 minutes |
| Technical contacts | 1 | 2 | 5 |
| Named Customer Success Engineer | No | No | Yes |
| Daily transaction quota per client | 2,000 | 4,000 | 6,000 |
| Maximum transactions per client per minute | 200 | 600 | 800 |

## What counts toward your bill

Each product is measured in its own unit.

| Unit | Used for | What counts as one | How it is measured |
| --- | --- | --- | --- |
| Client | Secrets Management and Modern PAM | A human user, application or server that initiates a remote session with Akeyless | Distinct clients, counted monthly |
| User | Password Manager | A person who consumes passwords through the web extension, console or mobile app | Distinct users, counted monthly |
| Connector | Multi-Vault Governance | An external vault connection (see below) | Distinct connectors, counted monthly |
| Certificate | Certificate Lifecycle Management | A valid (non-expired) certificate managed by Akeyless | Highest number of valid certificates during the contract year |
| Transaction | Encryption and KMS | A key operation, such as creating, retrieving, rotating or using a key | Monthly total |
| KMIP/TDE application | Encryption and KMS | A KMIP client, or a database instance that uses Akeyless TDE | Counted monthly |
| Tokenizer | Encryption and KMS | A Tokenizer object | Counted monthly |
| Cloud account | Cloud KMS | An AWS account, Azure subscription or Google Cloud project with keys synced to it | Counted monthly |
| HSM integration | Add-on | A connection between an Akeyless Gateway and an external HSM | Counted annually |

### Clients

Multiple instances of the same application count as one client. For Kubernetes, a client is identified by Access ID, cluster and namespace. For the identifier used by each authentication method, see [Akeyless Clients](https://www.akeyless.io/akeyless-clients/).

### Daily transaction quota per client

Each client has a daily transaction quota set by your support tier. Going over it is allowed, but each additional block of transactions the size of the quota counts as an additional client. For example, with a 2,000 quota, a client that makes 6,000 transactions in a day counts as three clients.

### Connectors

| External vault | One connector per |
| --- | --- |
| AWS Secrets Manager | Target (one AWS account and region) |
| GCP Secret Manager | Target (one GCP project) |
| Azure Key Vault | Key Vault |
| HashiCorp Vault | Vault |
| Kubernetes Secrets | Cluster, for every block of up to 10 namespaces |

For AWS and GCP, several connectors on the same target count once. Separate targets count separately, even if they point to the same account or project.

### Exceeding your quota

Akeyless may notify you when usage approaches or exceeds a purchased quota. Usage above the quota is reconciled and invoiced at the end of the 12-month contract period.

## Manage billing in the Console

Only account administrators can access billing.

1. In the Akeyless Console, select your user icon in the top-right corner.
2. Select **Account Settings**.
3. Open the billing area.

### Upgrade from Free

Select **Talk to an Expert** on the [pricing page](https://www.akeyless.io/pricing/) to discuss an Enterprise agreement.

### Track your usage

See [Usage Reports](https://docs.akeyless.io/docs/usage-reports) for usage dashboards, exports, permissions, alerts and organization-wide views across accounts.