---
title: Scanners
deprecated: false
hidden: false
metadata:
  robots: index
---
# Scanners

A scanner is a native Identity & Secrets Intelligence component that connects to an external environment through an Akeyless Target and Gateway, and inspects it for identities, secrets, certificates, and encryption keys. Each discovered object and the relationships between objects, such as which identity can access which secret. Objects evaluated against Identity & Secrets Intelligence security policies, which assess its risk posture and surface the resulting findings in Inventory.

From the Akeyless Console, under **Products > Identity & Secrets Intelligence > Scanners**, you can:

- **Create** a scanner
- **Update** a scanner
- **Delete** a scanner
- **Run a Scan**
- **View Scan History**
- **View Scan Details**

## Scanner Types

- [Akeyless Scanner​](doc:akeyless-scanner)
- [AWS Scanner](doc:aws-scanner)
- [Azure Scanner](doc:azure-scanner)
- [Claude Scanner](doc:claude-scanner)
- [GCP Scanner](doc:gcp-scanner)
- [GitHub Scanner](doc:github-scanner)
- [GitLab Scanner](doc:gitlab-scanner)​
- [Kubernetes Scanner](doc:kubernetes-scanner)

<Callout icon="📘" theme="info">
  ### **Scanning keys**

  The **Keys** object type is available on the Akeyless, AWS, Azure, and GCP scanners. It is off by default: add **Keys** to the scanner's **Object Type** scope to scan encryption keys.
</Callout>