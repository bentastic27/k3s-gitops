# k3s-gitops

Flux setup for the k3s box (Ubuntu desktop). Same layout as
[homelab-gitops](https://github.com/bentastic27/homelab-gitops), trimmed down to the
minecraft servers and the CoreDNS server that lets the Switch reach them.

## What's exposed

| Service | Type | Port(s) on the node |
|---|---|---|
| survival | NodePort | java `30565/tcp`, bedrock `30132/udp` |
| creative | NodePort | java `30566/tcp`, bedrock `30133/udp` |
| bedrockconnect | hostPort | `19132/udp` |
| coredns | host network, bound to `NODE_IP` | `53/udp`, `53/tcp` |
| opencode | NodePort | http `30496/tcp` |
| package-tracker | Traefik Ingress | `package-tracker.beansnet.net`, `pt.beansnet.net` |

bedrockconnect and coredns can't be NodePorts: the Switch only talks to them on their
standard ports (53 and 19132), which sit below the NodePort range. bedrockconnect uses
a hostPort.

coredns runs on the host network bound to `NODE_IP` only. A hostPort (or servicelb) on 53
hijacks the host's own DNS (127.0.0.53), which breaks image pulls whenever the pod is
down. If the node's IP changes, update the `cluster-vars` ConfigMap or coredns won't
start.

## Switch setup

Point the Switch's primary DNS at the node IP. The featured servers resolve to the node,
which lands on bedrockconnect, whose server list points at the NodePorts above.

## Init

```
kubectl create ns flux

# node IP used by the coredns hosts entries and bedrockconnect's server list
kubectl -n flux create configmap cluster-vars --from-literal=NODE_IP=192.168.1.x

# public repo, so no PAT or deploy key: flux pulls over anonymous HTTPS
kubectl apply -f https://raw.githubusercontent.com/bentastic27/k3s-gitops/main/flux/flux/gotk-components.yaml
kubectl apply -f https://raw.githubusercontent.com/bentastic27/k3s-gitops/main/flux/flux/gotk-sync.yaml
```

## cert-manager

cert-manager is installed by Flux with its CRDs. The production Let's Encrypt
`letsencrypt-dns-cluster-issuer` solves DNS-01 challenges through Route53 for
the `beansnet.net` hosted zone.

Before Flux applies the issuer, create the AWS credentials Secret in the `flux`
namespace (public repo, so the key isn't committed):

```
kubectl -n flux create secret generic route53-credentials-secret \
  --from-literal=accessKeyId='...' \
  --from-literal=secretAccessKey='...' \
  --from-literal=email='you@example.com' \
  --from-literal=hostedZoneId='Z...'
```

The key needs permission to manage Route53 records in the `beansnet.net` hosted
zone. Flux substitutes the AWS keys into the `cert-manager` namespace Secret
that the ClusterIssuer references, and the email and hosted zone ID into the
ClusterIssuer itself.

## OpenCode

Create the secret out-of-band before the pod starts (public repo, so credentials aren't committed):

- **OpenCode Console API key (`OPENCODE_API_KEY`):** **Restricted** with **Models: Request** (all other resources **None**).
- **GitHub fine-grained PAT (`GH_TOKEN`):** scoped to the repos the pod should access, with **Contents: Read and write** (and optionally **Pull requests: Read and write**).

```
kubectl create ns opencode
kubectl -n opencode create secret generic opencode-secrets \
  --from-literal=OPENCODE_PASSWORD=$(openssl rand -hex 32) \
  --from-literal=OPENCODE_API_KEY='oc_sk_...' \
  --from-literal=GH_TOKEN='github_pat_...' \
  --from-literal=GIT_AUTHOR_NAME='Your Name' \
  --from-literal=GIT_AUTHOR_EMAIL='you@example.com' \
  --from-literal=GIT_COMMITTER_NAME='Your Name' \
  --from-literal=GIT_COMMITTER_EMAIL='you@example.com'
```

Connect from a laptop on the LAN:

```
OPENCODE_PASSWORD='a-long-secret' opencode --server http://192.168.1.10:30496
```

To get the password:

```
kubectl -n opencode get secrets opencode-secrets -o json | jq -r '.data.OPENCODE_PASSWORD' | base64 --decode && echo
```

## Package Tracker

Package Tracker stores its SQLite database on a 1 Gi `local-path` PVC. Its CSRF
secret is generated automatically by `kubernetes-secret-generator`; Flux
installs the generator before applying this app, so no manual secret is needed.

Package Tracker is available through Traefik at
<https://package-tracker.beansnet.net> and <https://pt.beansnet.net>. The
Ingress requests a certificate from `letsencrypt-dns-cluster-issuer` and
redirects HTTP to HTTPS. The Deployment runs one replica and uses the `Recreate`
strategy, so SQLite never has two writers.
