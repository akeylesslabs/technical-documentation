---
title: Public CA Compatibility Matrix
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
---
This page lists the public Certificate Authorities (CAs) that work with an Akeyless [PKI Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates), how each one connects, and how domain ownership is validated.

To issue a certificate from any of these CAs, create the CA target first, and then create a PKI issuer that points to it. For the full flow, see [Public CA](https://docs.akeyless.io/docs/public-ca).

## Connection and Validation by Provider

| Provider               | Target                                                             | Protocol                 | DNS-01        | HTTP-01       | Email |
| ---------------------- | ------------------------------------------------------------------ | ------------------------ | ------------- | ------------- | ----- |
| Let's Encrypt          | [Let's Encrypt](https://docs.akeyless.io/docs/lets-encrypt)        | ACME v2                  | Yes           | Yes (default) | No    |
| DigiCert               | [DigiCert](https://docs.akeyless.io/docs/digicert-target)          | ACME v2                  | Yes           | Yes           | No    |
| Google Trust Services  | [Google CA](https://docs.akeyless.io/docs/google-ca-target)        | ACME v2                  | Yes           | Yes           | No    |
| Any ACME (RFC 8555) CA | [Generic ACME](https://docs.akeyless.io/docs/acme-target)          | ACME v2                  | Yes (default) | Yes           | No    |
| ZeroSSL                | [ZeroSSL](https://docs.akeyless.io/docs/zerossl-target)            | REST API                 | No            | No            | Yes   |
| GoDaddy                | [GoDaddy](https://docs.akeyless.io/docs/godaddy-target)            | REST API                 | No            | No            | Yes   |
| GlobalSign GCC         | [GlobalSign](https://docs.akeyless.io/docs/globalsign-target)      | SOAP API                 | No            | No            | No    |
| GlobalSign Atlas       | [GlobalSign Atlas](https://docs.akeyless.io/docs/globalsign-atlas) | REST API with mutual TLS | No            | No            | No    |
| Sectigo                | [Sectigo](https://docs.akeyless.io/docs/sectigo-target)            | REST API                 | No            | No            | No    |

Notes:

- **Generic ACME** also accepts the challenge type `none`. Use it only when every domain in the request is already approved on the ACME server. It requires External Account Binding (EAB).
- **ZeroSSL and GoDaddy** send a validation email to the domain owner. The Gateway reads that email from an IMAP mailbox and completes the validation for you.
- **GlobalSign GCC, GlobalSign Atlas, and Sectigo** do not run a challenge from Akeyless. The domains must already be validated in your account with the CA. Akeyless places the order and waits for the CA to issue the certificate.

## DNS Providers for DNS-01

The DNS-01 challenge needs a second target that holds the credentials of your DNS provider. The same DNS targets work with Let's Encrypt, DigiCert, Google CA, and Generic ACME.

| DNS provider    | Target                                                               | Extra parameter on the CA target |
| --------------- | -------------------------------------------------------------------- | -------------------------------- |
| Amazon Route 53 | AWS target                                                           | `--hosted-zone`                  |
| Azure DNS       | Azure target                                                         | `--resource-group`               |
| GCP Cloud DNS   | GCP target                                                           | `--gcp-project` (optional)       |
| Cloudflare      | [Cloudflare target](https://docs.akeyless.io/docs/cloudflare-target) | `--dns-zone`                     |
| Other providers | [Custom DNS target](https://docs.akeyless.io/docs/custom-dns-target) | None                             |

The DNS target must be allowed to create and delete TXT records in the zone. For the permissions of each provider, see [DNS provider permissions for DNS-01](https://docs.akeyless.io/docs/lets-encrypt#dns-provider-permissions-for-dns-01).

## Credentials Needed for Each Target

| Provider              | What the target needs                                                                                                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Let's Encrypt         | An email address for the ACME account.                                                                                                                                                       |
| DigiCert              | An email address for the ACME account, and an EAB key ID and HMAC key. Optional: a CertCentral API key, so that renewal reissues the existing DigiCert order and does not place a new order. |
| Google Trust Services | An email address for the ACME account, and an EAB key ID and HMAC key.                                                                                                                       |
| Generic ACME          | The ACME directory URL and an email address for the ACME account. Optional: an EAB key ID and HMAC key, and a CA certificate for a private ACME server.                                      |
| ZeroSSL               | A ZeroSSL API key, and the IMAP username, password, and server name of the mailbox that receives the validation email.                                                                       |
| GoDaddy               | A GoDaddy API key and secret, and the IMAP username, password, and server name of the mailbox that receives the validation email. A customer ID is needed to renew imported certificates.    |
| GlobalSign GCC        | The account username and password, the profile ID, and the contact first name, last name, phone, and email.                                                                                  |
| GlobalSign Atlas      | An API key and API secret, and a mutual TLS certificate and key.                                                                                                                             |
| Sectigo               | The account username and password, the customer URI, the organization ID, the certificate profile ID, and the external requester emails.                                                     |

## Auto-Renewal

Auto-renewal is set on the PKI issuer and not on the CA target. Use `--auto-renew` and `--scheduled-renew` together with `--destination-path`, as described in [Public CA](https://docs.akeyless.io/docs/public-ca).

## Limits

- A PKI issuer that uses a public CA target does not accept an ML-DSA (post-quantum) key. Use an RSA or EC key.
- Let's Encrypt does not accept a requested `ttl`. It always uses its own default lifetime.
