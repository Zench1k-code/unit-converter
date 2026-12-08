# Unit converter

## What it does

A tiny HTTP service that converts between units of length (m, km, mi, ft),
mass (kg, g, lb) and temperature (c, f, k). Standard library only.

## Run

    scripts/run.sh

Listens on `$PORT` (default **8080**). Example:

    curl "localhost:8080/convert?value=10&from=km&to=mi"

## Endpoints

- `GET /healthz` returns 200 `{"status": "ok"}`
- `GET /convert?value=..&from=..&to=..` returns the converted value

## Configuration

- `PORT` - the port to listen on (default 8080)
- `GREETING` - text returned by `GET /` (default `hello`)
- `API_KEY` - a secret; `GET /` only reports whether it is set, never its value

## Test

    scripts/test.sh

Prints `TESTS: n/n` and exits 0 when everything passes.

## Examples

    curl "localhost:8080/convert?value=100&from=c&to=f"
    curl "localhost:8080/convert?value=1&from=kg&to=lb"

## Deploy

Every push to `main` runs CI: the tests, then the image is built, smoke-tested,
scanned with Trivy and pushed to `ghcr.io/zench1k-code/unit-converter:<full commit SHA>`.

To deploy an image, put its full SHA in `image:` in `k8s/deployment.yaml`, open a
pull request and merge it. Argo CD (`argocd/application.yaml`) watches `k8s/` on
`main` and applies it to the cluster within three minutes.

Once per new cluster:

    kubectl create secret generic app-secret --from-literal=API_KEY=$(openssl rand -hex 16)
    kubectl apply -f argocd/application.yaml

Monitoring (Prometheus on 9090, Grafana on 3000 with dashboards/unit-converter.json):

    docker compose -f monitoring/compose.yaml up -d --build

## Rollback

Argo CD deploys what is on the `main` branch, from the `k8s` folder.
To roll back, undo the commit that deployed the bad version, with a new commit:

    git log --oneline -- k8s/deployment.yaml
    git revert <the commit that changed the image>
    git push

Argo CD deploys the previous version within three minutes. Do not use
`kubectl rollout undo`: self-heal would put the bad version back.
