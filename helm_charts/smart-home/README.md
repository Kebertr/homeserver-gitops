# Private lamp controls

The Tailscale operator forwards TCP 443 to a ClusterIP Service. Nginx
terminates HTTPS with a cert-manager certificate for lamps.kebert.se and
forwards to Java on pod loopback. A NetworkPolicy allows ingress from the
tailscale namespace. Verify K3s network policy enforcement is enabled.
The API has no login. Restrict TCP 443 to intended users in tailnet policy
and review any broader grants including tag:k8s. Do not enable Funnel
or add a Cloudflare Tunnel route.

## Before syncing GitOps

1. Merge the smart-home app's image workflow and Dockerfile to main and
   verify GHCR publication. For reproducible updates set image.tag to the
   workflow's sha-<12 hex digits> tag. Pushing latest alone won't restart pods.
2. Ensure the cluster can reach both reserved bulb IPs. From the smart-home
   **app** checkout with a populated .env and the intended kubectl context,
   run the following in Bash. Compose handles the quoted local keys.

```bash
set -eo pipefail
kubectl create namespace smart-home --dry-run=client -o yaml | kubectl apply -f -
docker compose config --format json | python3 -c '
import json, sys
env = json.load(sys.stdin)["services"]["lamps"]["environment"]
data = {k:v for k,v in env.items() if k.startswith("LAMP_")}
for n in (1,2):
    for field in ("ID","IP","KEY","VERSION"):
        if not data.get(f"LAMP_{n}_{field}"):
            sys.exit(f"Missing lamp {n} {field}")
json.dump(dict(apiVersion="v1", kind="Secret", metadata=dict(name="smart-home-lamps"), stringData=data), sys.stdout)
' | kubectl -n smart-home apply --server-side -f -
```

If GHCR is private, provision a registry secret in smart-home and set
`imagePullSecrets: [{name: ghcr}]` to match. Restart the Deployment after
changing lamp credentials.

## DNS and verification

After Argo CD syncs, check the following.

```sh
kubectl -n smart-home get certificate,pods,service
kubectl -n smart-home rollout status deployment/smart-home
```

Find the lamps machine in Tailscale admin and create a Cloudflare **DNS only**
A record named lamps pointing to its Tailscale IPv4 (100.x.y.z). Check for
conflicting AAAA or CNAME records. Update DNS if the proxy gets a new IP.
The public record and certificate disclose the hostname. For private DNS,
use a tailnet split DNS resolver for lamps.kebert.se instead.

From an authorized device run `curl -fsS https://lamps.kebert.se/health`.
Confirm a lamp responds in the UI. Health checks only test the HTTP server.
Disconnect Tailscale and verify a fresh connection from cellular fails.
