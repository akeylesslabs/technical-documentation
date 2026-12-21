---
title: kubectl Access
excerpt: Short-lived certificate for accessing a Kubernetes cluster by way of kubectl
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Below we will describe how to configure kubectl to work with short-lived certificates to access a Kubernetes (K8s) cluster using an Akeyless PKI Cert Issuer. The advantage of this approach is that there is no need to manage client certificates. Clients identify to the Akeyless account with one of the available Auth Methods and receive a short-lived certificate that can be used to access the Kubernetes cluster by way of kubectl.

> ℹ️ **Note:**
>
> This flow uses RSA keys: the `kube-exec-creds` output mode needs an RSA client private key. For the post-quantum cryptography (PQC) options in Akeyless Certificate Lifecycle Management (CLM), see [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

## Setup

1. Upload the CA key together with the CA certificate of the Kubernetes cluster into your Akeyless account (if you are using Minikube, they are located in `~/.minikube/ca.key` and `~/.minikube/ca.crt`).

    ```shell
    akeyless clm create signer-key \
    --name myK8SCA \
    --import \
    --alg RSA2048 \
    --key-file-path ~/.minikube/ca.key \
    --cert-file-path ~/.minikube/ca.crt
    ```

2. Create a new PKI Cert Issuer:

    ```shell
    akeyless clm create root-ca-issuer \
    --name myK8SCertIssuer \
    --signer-key-name myK8SCA \
    --ttl 300 \
    --allowed-domains minikube-user \
    --organizations system:masters
    ```

    To read more about PKI Certificate Issuers, follow this [link](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates).

    In this case, we created an Issuer that will issue a certificate with an expiration time of up to 5 minutes with `system:masters` access permissions. For further reading, check [this page](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) in the Kubernetes documentation.

3. On the client side, generate a client private key, from which the public key will be extracted (note that this key is useless without a signed certificate)

    ```shell
    openssl genrsa -out /home/user/kubectl-client.key 2048
    ```

4. On the client side, set the kubeconfig file to work with the Akeyless PKI Cert Issuer to fetch the client access certificate as follows:

    ```yaml
    users:
    - name: minikube
    user:
        exec:
        apiVersion: client.authentication.k8s.io/v1
        args:
        - clm
        - create
        - certificate
        - --issuer-name
        - myK8SCertIssuer
        - --key-file-path
        - /home/user/kubectl-client.key
        - --common-name
        - minikube-user
        - --output-mode
        - kube-exec-creds
        command: akeyless
    ```
