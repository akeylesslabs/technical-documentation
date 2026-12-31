---
title: Kubernetes in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
The SSH bastion signs in to the cluster with the item's dynamic secret, so the user never sees the cluster's credentials.

**Item requirement:** for Kubernetes apps, including your own `k9s` and `kubectl`, the dynamic secret must allow port forwarding ([Desktop App Admin Setup](doc:desktop-app-admin-setup)).

If the item allows more than one namespace, choose one under **Connection options**.

## In a terminal

Choose a terminal (labeled "the bastion's kubectl"). A `kubectl>` shell opens on the cluster.

## In a Kubernetes app: Lens, OpenLens, Freelens, Headlamp

Choose the app and click **Connect**. The cluster appears in the app as `akeyless-<item>`, in the item's namespace. The kubeconfig the app uses holds no credentials.

* A Kubernetes app reads new clusters only when it starts. If it was already open, quit it and click **Connect** again.
* The session ends when the app disconnects from the cluster, or on **Disconnect**.

## Your own k9s or kubectl

`k9s` and `kubectl` installed on your computer are listed under **Kubernetes apps** as "On this computer, in a terminal". A terminal opens connected to the session's cluster. Your own clusters and `~/.kube/config` are not touched.

## In a browser or the Akeyless Secure Window

If the item has a dashboard URL, the browser opens the Kubernetes dashboard. Otherwise, it shows the same `kubectl>` shell as the terminal.
