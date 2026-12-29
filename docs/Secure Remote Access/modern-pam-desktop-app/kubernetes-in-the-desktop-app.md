---
title: Kubernetes in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
The SSH bastion logs in to the cluster with the item's dynamic secret, so the app never fetches the cluster's credentials. Every route uses the same target, `namespace@cluster-endpoint`:

* **Cluster endpoint:** the item's Secure Remote Access cluster endpoint, as `host:port` (`https://k8s.internal:6443` becomes `k8s.internal:6443`; HTTPS with no port is 443).
* **Namespace**, the first of:
  1. the namespace you chose under **Connection options**;
  2. a `k8s-namespace:` tag on the item;
  3. the dynamic secret's own namespace (for a fixed service account, its namespace; for dynamic accounts, the first allowed namespace that is not `*`);
  4. `default`.
* The certificate issuer, bastion, and Gateway are found as for SSH.

## In a terminal: the bastion's kubectl shell

Choose a terminal (labeled "the bastion's kubectl"). The bastion opens a `kubectl>` shell on the cluster:

```shell
akeyless connect --generate-key -t demo@k8s.internal:6443 -n /team/k8s-dynamic \
  -c /team/ssh-issuer -v bastion.example.com:2222 -g https://gw.example.com … --token ***
```

## In a Kubernetes app: Lens, OpenLens, Freelens, Headlamp

The bastion runs `kubectl proxy` with the item's credentials, and the app forwards a local port to it.

* The app waits until the proxy is ready before opening the app.
* It writes `~/.kube/akeyless-pam-<item>-<session>.yaml`, readable by the user only. The file points at a local relay on `127.0.0.1` and holds **no credentials**.
* Lens and its forks read every kubeconfig file in `~/.kube`. Headlamp is started with `KUBECONFIG` set to the file. The cluster appears as `akeyless-<item>`, in the item's namespace.
* A Kubernetes app reads new clusters only when it starts. If it was already open, quit it and click **Connect** again; the open session is reused.
* The session ends 30 seconds after the app's last connection closes, or on **Disconnect**, and the file is removed.

**Item requirement:** the dynamic secret must allow port forwarding (`--secure-access-allow-port-forwading true`). Without it, the bastion does not start the proxy.

## Your own k9s or kubectl

`k9s` and `kubectl` installed on your computer are listed under **Kubernetes apps** as "On this computer, in a terminal". They use the same tunnel and kubeconfig, without writing the kubeconfig or running the tunnel command by hand.

* **Where they are found:** on macOS, Homebrew, MacPorts, `~/.local/bin`, `~/bin`, Rancher Desktop, Docker Desktop, asdf, the Google Cloud SDK, then `PATH`; on Windows, winget, Scoop, Chocolatey, Docker Desktop, Rancher Desktop, then `PATH`.
* **The window:** the terminal you last used for SSH (macOS), or a console window (Windows). Its `KUBECONFIG` is the session's file only, so your own clusters and `~/.kube/config` are not touched.
* **k9s** starts on the session's context. **kubectl** starts your own shell (zsh, bash, or fish) with your startup files, aliases, and plugins. The session's `KUBECONFIG` is set again after your startup files, so a `KUBECONFIG` exported in `~/.zshrc` cannot point the window at another cluster.
* **When it ends:** the window holds the session. It ends 30 seconds after k9s or the shell exits, or on **Disconnect**.

## In a browser or the Akeyless Secure Window

If the item has a dashboard URL, the browser opens the Kubernetes dashboard. Otherwise, the browser shows the same `kubectl>` shell as the terminal, in the item's namespace.

The Mac App Store build opens Kubernetes items in a browser only.
