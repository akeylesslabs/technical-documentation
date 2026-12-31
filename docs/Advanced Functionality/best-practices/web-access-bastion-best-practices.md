---
title: Web Access Bastion Best Practices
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
* **Web Access Bastion location** should be as close as possible to your Gateway to minimize latency. Use SRA Bastion in any environment or region, with a dedicated Gateway. In addition, your Bastion server should run with a dedicated identity in an isolated environment.

* **Configure TLS** - Akeyless Bastion should always be used with TLS. If you are working with Load Balancers or reverse proxies in front of your Bastion, TLS should be used for all network connections to ensure all traffic is encrypted in transit.  

* **Isolation mode** - Can be set with `list` permissions to ensure users will get their access only by way of isolated sessions. In addition, allowlist the relevant domains and force `HTTPS` connections only to enable credentials injection.

* **Required resources** - Default resources depend on the component. If your web targets require high resolution or multiple concurrent sessions, increase the resources up to your needs.
    * SRA web bastion (unified Gateway chart, `sra.webConfig.resources`): requests of 1 vCPU and 2 GB memory.
    * Zero Trust Web Access web worker (`webWorker.resources`): requests of 1 vCPU and 1 GiB memory, with a 2 GiB memory limit. For heavy browsing, use requests of 2 vCPU and 3 GiB, with a 4 GiB memory limit.

* **Forward Logs** - From your bastions to any logging system, to constantly track and monitor your users' activity.
