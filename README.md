# kubectl-decode

Simple script that decodes kubernetes secrets.

## Install

Prerequisites:

- [`kubectl`](https://kubernetes.io/docs/tasks/tools/#kubectl)
- [`yq`](https://github.com/mikefarah/yq)

Copy [`kubectl-decode`](./kubectl-decode) to `$PATH` and make it executable.

## Usage

```shell
kubectl decode -n a-namespace a-secret
```

For more options, type

```shell
kubectl decode --help
```

```
Decode kubernetes secrets

Examples:
    # Decode a secret in a namespace
    kubectl decode -n a-namespace secret-one

    # Decode a secret from STDIN
    kubectl get -n a-namespace secret-one -o yaml | kubectl decode -

Options:
    -n, --namespace='':
        If present, the namespace scope for this CLI request
    --cluster='':
        The name of the kubeconfig cluster to use
    --context='':
        The name of the kubeconfig context to use
    --kubeconfig='':
        Path to the kubeconfig file to use for CLI requests
    -h, --help:
        Prints this help and exits

Usage:
    kubectl-decode [-h|--help] [--kubeconfig KUBECONFIG] [--cluster CLUSTER] [--context CONTEXT] [-n|--namespace NAMESPACE] SECRET
```
