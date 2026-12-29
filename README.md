# Tasks app: two small services

A to-do API that calls a tiny stateless function to clean up task titles.

| Service | Folder | Port | What it does |
|---|---|---|---|
| tasks-api | `services/tasks-api` | 5000 | CRUD for tasks. Calls `title-normalizer` when a task is created. |
| title-normalizer | `services/title-normalizer` | 5001 | One function: `POST /invoke` trims a title, collapses spaces, capitalizes the first letter. |

If `title-normalizer` is down, `tasks-api` still creates the task with the raw title and `"normalized": false`.

## Endpoints

tasks-api:

- `GET /health`
- `GET /tasks`
- `POST /tasks` with `{"title": "..."}`: 201, or 400 for an empty title or a non-JSON body
- `GET /tasks/<id>`: 200 or 404
- `DELETE /tasks/<id>`: 204 or 404

title-normalizer:

- `GET /health`
- `POST /invoke` with `{"title": "  buy   milk "}` returns `{"title": "Buy milk"}`; 400 if `title` is not a string

## Run (two terminals)

Each service has its own `requirements.txt`.

```bash
# terminal 1
cd services/title-normalizer
pip install -r requirements.txt
flask --app app:create_app run --port 5001

# terminal 2
cd services/tasks-api
pip install -r requirements.txt
NORMALIZER_URL=http://localhost:5001 flask --app app:create_app run --port 5000
```

Try it:

```bash
curl -X POST localhost:5000/tasks -H 'Content-Type: application/json' -d '{"title": "  buy   milk "}'
curl localhost:5000/tasks
```

Stop terminal 1 and create another task: it still works, with `"normalized": false`.

## Test

Run in each service folder:

```bash
pytest
```

## What each meeting covers

The repo grows meeting by meeting. First a pipeline (`.github/workflows/ci.yml`), later containers, infrastructure and monitoring. Find your meeting below to see what it covers. Nothing here is homework, and later topics are planned: order and details may change.

### Meeting 1: first CI

A workflow that runs on every push: check out the code, set up Python, install the requirements, run `pytest`.

Tasks: break a test on a branch and read the red run. Find which step failed and why.

### Meeting 2: CI in depth

The same workflow for both services and several Python versions (a matrix). The test output is saved as an artifact. A Bandit security scan writes an HTML report, also saved as an artifact. `continue-on-error` lets the job go on when Bandit finds something.

Tasks: read the matrix and `upload-artifact` parts of the [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax). Download an artifact from a run page and open it.

### Meeting 3: CD with GitHub Pages

A `deploy` job that waits for `run_tests` (`needs`), downloads the two Bandit reports, builds an `index.html` and publishes everything with GitHub Pages. Then a gate: the deploy runs only from `main`, and changes arrive through a pull request. Pages needs a public repo on a free account, and what you publish is public.

Docs: [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).

Tasks:

1. Auto-generated API docs: add any tool that documents Flask code, run a command that creates the HTML, upload it, publish it on your site and link it from the index page. Do not change `services/`. [pdoc](https://pdoc.dev/) is one easy option.
2. Deploy only when a pull request is merged (look at the `pull_request` activity types and the `merged` field).
3. Read your whole `ci.yml` and explain each job to yourself.

### Coming later (planned)

- Docker: a Dockerfile for each service, images, layers, running containers. Docs: [Docker build best practices](https://docs.docker.com/build/building/best-practices/).
- Docker Compose: running both services together, publishing an image to a registry. Docs: [Docker Compose](https://docs.docker.com/compose/).
- Quality and security: image scanning, Dependabot, lint gates. Docs: [Securing your software supply chain](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain).
- Infrastructure as code with Terraform and the Docker provider (no cloud account). Docs: [kreuzwerker/docker provider](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs).
- Monitoring: metrics from the app, Prometheus, Grafana. Docs: [Prometheus overview](https://prometheus.io/docs/introduction/overview/).





## Workshop 10 Bonus Tasks notes

### Task 1: the colleague's changes
`terraform plan` named two things:

- `docker_container.normalizer["dev"]`: `~` (update in-place)
- `docker_container.api["staging"]`: `+` (create)

`curl` to dev (port 8100):

- before `terraform apply`: `{"id":1,"normalized":false,"title":"  buy   MILK "}`
- after `terraform apply`: `{"id":2,"normalized":true,"title":"Buy MILK"}`

### Task 2: which edit replaces

| Edit | My guess | What the plan showed |
|---|---|---|
| (a) `restart = "unless-stopped"` | change in place | `~` on `api["dev"]` and `api["staging"]`, no `forces replacement`. `Plan: 0 to add, 2 to change, 0 to destroy.` |
| (b) second `env` entry (`LOG_LEVEL=debug`) | forces replacement | `-/+` on `api["dev"]` and `api["staging"]`, `forces replacement` on `env`. `Plan: 2 to add, 0 to change, 2 to destroy.` |
| (c) host port 8100 -> 8101 | forces replacement | `-/+` on `api["dev"]` only, `forces replacement` on `ports.external`. `Plan: 1 to add, 0 to change, 1 to destroy.` Output `dev_url` also changed. |



## Workshop 11 Bonus Tasks notes

### Task 1: a tag that does not exist

Events line that names the problem:

```
Warning  Failed  34s (x3 over 74s)  kubelet  spec.containers{api}: Failed to pull image "tasks-api:does-not-exist": failed to pull and unpack image "docker.io/library/tasks-api:does-not-exist": failed to resolve reference "docker.io/library/tasks-api:does-not-exist": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed
```

Fixed by restoring the tag tasks-api:local and applying again; the Pod is Running.

### Task 2: what the cluster added

`kubectl get pod tasks-api -o yaml` prints 134 lines; my file `kubernetes/tasks-api-pod.yaml` has 10.

I wrote only `apiVersion`, `kind`, `metadata.name`, the container name, `image` and `containerPort` (as in Step 1). The cluster added the rest of the lines (for example `annotations`, `creationTimestamp`, `generation`, `namespace`, `resourceVersion`, `uid`, `imagePullPolicy: IfNotPresent`, `restartPolicy`, `nodeName`, the whole `status` block with the live state of the Pod etc.)



## Workshop 12 Bonus Tasks notes

### Task 1 (selector no Pod has)

`kubectl port-forward` failed with `error: timed out waiting for the condition`

### Task 2 (what the Deployments created):

| Deployment | ReplicaSets | Pods | Labels |
|---|---|---|---|
| `tasks-api` | 2 (old one has 0 Pods) | 3 | `app=tasks-api`, `pod-template-hash` |
| `title-normalizer` | 1 | 3 | `app=title-normalizer`, `pod-template-hash` |



## Workshop 13 Bonus Tasks notes

### Task 1 (a path the app lacks)
Results: new Pod Running 0/1, probe fails with 404, old Pods keep serving

### Task 2 (a missing Secret)
Results: new Pod CreateContainerConfigError, secret not found, old Pods keep serving



## Workshop 14 Bonus Tasks notes

### Tasks (A request that fits nowhere, six replicas)

Results: 
- CPU request and limit 10: 
` Warning  FailedScheduling  88s   default-scheduler  0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu. preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.`

- title-normalizer with 6 replicas: 3 Pods on each worker



## Workshop 15 Bonus Tasks notes

- values-small.yaml was created. After upgrade with -f (revision 6) each service has 2 Pods with smaller resources

- helm template | kubectl diff -f -: default values would change replicas 2 -> 3 and raise CPU/memory on both Deployments