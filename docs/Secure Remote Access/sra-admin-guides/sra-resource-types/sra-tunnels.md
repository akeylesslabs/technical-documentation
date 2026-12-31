---
title: Tunnels
excerpt: Using Akeyless Connect
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Akeyless Secure Remote Access solution has a built-in `Tunnel` mode, which can be used to connect with various native and thick clients to remote hosts by way of Akeyless SRA SSH server, supported with connection-level audit events.

While your local machine uses the [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect) CLI, any thick client can be used to establish the connection to a remote server within your internal network by way of the Akeyless SRA SSH server.

## Prerequisites

* [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect) configured.

* The [Secure Remote Access server](https://docs.akeyless.io/docs/sra-setup-k8s) deployed.

* An [SRA access rule](https://docs.akeyless.io/docs/sra-rbac-model) for each user on the item that you connect with, with the `allow_access`, `request_access`, or `justify_access_only` capability. For example, `akeyless set-role-rule --role-name <role-name> --path </path/to/item> --rule-type sra-rule --capability allow_access`.

## Limitations

Because tunnel connections use end-to-end encryption between the client and the remote target, the SRA bastion cannot inspect the traffic. This has two important implications:

* **No session recording**: Tunnel connections are not recorded. Traffic is encrypted between the client and the target, so the bastion cannot capture session content.
* **Secretless access is not supported**: Unlike [portal-based connections](https://docs.akeyless.io/docs/sra-portal), tunnels require the user to have explicit `Read` permission on the secret item in Akeyless. The bastion cannot inject credentials into the tunnel without the user being able to see them.

## Usage

> ⚠️ **Warning:**
>
> For security reasons, please bind services only to the **local interface**. You can use local port forwarding to access the service that is listening on the remote server.

Connections on the local machine made to the forwarded port will, in effect, connect to the remote machine.

```shell
akeyless connect --target <user>@<targetserver> \
--via-sra sra-host:port \
--tunnel='-L 127.0.0.1:<port>:<targetserver>:<port>' \
--cert-issuer-name "<Path/To/SSHCertIssuer>" \
--name "/Path/To/Secret" \
--sra-ctrl-proto "https"
```

Where:

* `target`: The target resource, for example, `user@ssh-server[:port]`, `us-east-2`, and `mysql-server:3306`

* `--via-sra`: SRA host, which the connection will go through. For example: `sra-host:port`.
    * With unified Gateway, use `-g <your-gateway-ip[:port]>` instead of `--via-sra`.

* `--tunnel`: SSH tunnel setting, for example, `-T='-L 127.0.0.1:<port>:127.0.0.1:<port>'`

* `cert-issuer-name`: Optional. If already set in your CLI profile (`akeyless configure --cert-issuer-name`), alternatively provide the full path to the [SSH Cert Issuer](https://docs.akeyless.io/docs/sra-ssh-certificates) to establish the connection to the bastion.

* `name`: Full name of the secret item to use to connect. For example, use a Dynamic or a Rotated Secret for a database or RDP connection, or a Static Secret that contains the target system credentials.

* `command`: Command to execute on the target remote host (useful for non-interactive mode). For example, `-C='ls -al'`

* `ssh-extra-args`: Additional SSH arguments (except -i).

### RDP

To connect to a remote desktop server by way of the Akeyless SRA server from your local terminal, run the following command, and open your Remote Desktop client, where you should use the localhost endpoint to connect to your remote server.

```shell
akeyless connect -t <RDP User>@<RDP Host> \
--via-sra sra-host:port \
--tunnel='-L 127.0.0.1:3389:<RDP Host>:3389' \
-c "<Path/To/SSHCertIssuer>" \
-n "/Path/To/RDP/Dynamic/Secret"
```

Once the tunnel is opened, you can connect with your local RDP client to the `TargetServer` using your localhost port by way of SRA.

### Kubernetes

#### kubectl

To connect with a remote Kubernetes cluster using a thick client, you can leverage the Akeyless Kubernetes Tunnel that will start a proxy service on your remote Kubernetes server, by way of the SRA.

First, you can use the following template as an example to add to your `~/.kube/config` file:

```yaml ~/.kube/config
apiVersion: v1
clusters:
- cluster:
    server: http://127.0.0.1:2345
  name: test-tunnel
contexts:
- context:
    cluster: test-tunnel
    user: test-tunnel
  name: testunnel
current-context: testunnel
kind: Config
preferences: {}
users:
- name: test-tunnel
```

Then, use the following command to create the tunnel using the same port number as your local server (2345) in the `kubeconfig` file:

```shell
akeyless connect -t <k8s.server.host> \
 -n "/Path/To/K8s/Dynamic/Secret" \
 -c "/Path/To/SSHCertIssuer" \
 --via-sra sra-host:port \
 --sra-ctrl-proto https \
 --k8s-tunnel 2345
```

> ℹ️ **Note:**
>
> A remote port on the SSH bastion will automatically be allocated based on availability.

Once that's done, **in a new terminal tab** you can run `kubectl` commands as normal after switching to the above `kubectl` context.

#### Lens

Similarly, after having run the `akeyless connect` command as in the previous section, to work with [Lens](https://lenshq.io/) Kubernetes IDE, open your Lens Settings > Proxy and set the proxy server with your localhost interface in the following format: [http://127.0.0.1:2345](http://127.0.0.1:2345).

Now, you can start interacting with your remote Kubernetes API server using the tunnel.

For example, to add a new cluster to Lens add, you can use the following `kubeconfig` reference:

```yaml
apiVersion: v1
clusters:
- cluster:
    server: http://127.0.0.1:2345
  name: AKEYLESS_Lens_K8S
contexts:
- context:
    cluster: AKEYLESS_Lens_K8S
    user: AKEYLESS_Lens_K8S
  name: AKEYLESS_Lens_K8S
current-context: AKEYLESS_Lens_K8S
kind: Config
preferences: {}
users:
- name: AKEYLESS_Lens_K8S
```

Where the `server` should point to your local tunnel port.

### SSH Tools

To work with your native SSH tools, you can run a local tunnel on your host:

```shell
akeyless connect -t <user>@<targetServer> \
 --via-sra sra-host:port \
--tunnel='-L 127.0.0.1:<localPort>:<targetServer>:<targetPort>'
```

Then, any SSH client (such as **SecureCRT**, **PuTTY**, **tmux**, and so on) can be used to establish connections to the remote `targetServer`. After running the above command to open the tunnel, on your SSH client, open a connection to `127.0.0.1:localPort` to connect with your remote server.
