# CI/CD Setup Runbook — Online Boutique → henpot-shop

Follow sections A→J in order. Each step marked:
- **[YOU]** — you do in a web UI or something I shouldn't automate
- **[ME]** — I can run with Bash/kubectl once you say "proceed with section X"
- **[BOTH]** — you provide input, I apply

Nothing is executed until you explicitly approve a section.

---

## A. [YOU] Fork the repo on GitHub

1. Browser → `https://github.com/GoogleCloudPlatform/microservices-demo`
2. Click **Fork** → owner = your account (e.g. `Sivaprakash-sm`) → name `microservices-demo` → **Create fork**
3. In your fork, go to **Settings → Secrets and variables → Actions** — nothing to do there (we're using Jenkins)
4. Note the clone URL: `https://github.com/<you>/microservices-demo.git`
5. Create a **GitHub Personal Access Token** (PAT) for Jenkins:
   - User → Settings → Developer settings → Personal access tokens → Fine-grained → **Generate new token**
   - Repository access: only your fork
   - Permissions: Contents = Read, Metadata = Read, Webhooks = Read & Write
   - Copy the `github_pat_*` token — you'll paste into Jenkins credentials in section G

## B. [YOU + ME] Add Jenkinsfile + sonar-project.properties to your fork

Two files to commit at repo root + src/frontend:

- **[YOU]** clone your fork locally, OR edit via GitHub web UI
- **[ME]** I have the two files ready in `/private/tmp/claude-502/s/241995634991/scratchpad/`:
  - `Jenkinsfile` → repo root (`/Jenkinsfile`)
  - `sonar-project.properties` → `/src/frontend/sonar-project.properties`

Commit message suggestion: `ci: add Jenkinsfile + sonar config for frontend pipeline`

## C. [YOU] Add `docker.henpot.com` DNS A record + certbot

At GoDaddy:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `docker` | `20.235.153.106` | 600 |

Then on henpot-components VM (in tmux):
```
tmux new -s certbot
sudo certbot certonly --manual --preferred-challenges dns \
  --email aathishiva2019@gmail.com --agree-tos --no-eff-email \
  -d docker.henpot.com
```
Add TXT `_acme-challenge.docker` at GoDaddy with the token. Press Enter.

## D. [ME — on your approval] Create Nexus Docker hosted repo + Ingress

I'll:
1. Create Nexus blob store `docker-blob`
2. Create hosted Docker repo `docker-hosted` (HTTP connector port 8082, strict content validation, no redeploy)
3. Enable Docker Bearer Token Realm
4. Create role `nx-docker-pushpull` (push+pull on docker-hosted)
5. Create user `jenkins-ci` (password auto-gen, saved to `/root/henpot-creds/nexus-jenkins-ci.txt`)
6. Create K8s TLS secret `docker-henpot-com-tls` in the nexus namespace from the cert in C
7. Create Ingress `docker-registry` routing `docker.henpot.com` → nexus svc port 8082

Verification after I apply:
- `curl -u jenkins-ci:<pass> https://docker.henpot.com/v2/_catalog` returns `{"repositories":[]}`
- `docker login docker.henpot.com -u jenkins-ci` works (run from your Mac on home WiFi)

## E. [ME — on your approval] Create SonarQube project + user token

I'll:
1. Create project `online-boutique-frontend` via SonarQube API
2. Create user `jenkins-ci-sonar` with "Execute Analysis" permission on that project
3. Generate token, save to `/root/henpot-creds/sonar-jenkins-token.txt`

## F. [ME — on your approval] Generate Jenkins deploy SSH keypair + install on henpot-shop

I'll:
1. Generate a new ed25519 keypair on henpot-components (NOT reusing your personal key)
2. Private key → stored as Jenkins credential in step G
3. Public key → appended to `/home/shiv/.ssh/authorized_keys` on henpot-shop, with an SSH `from="20.235.153.106"` restriction

**Approval note**: this modifies `authorized_keys` on henpot-shop — technically a change to a running system. I'll show you the exact line before adding.

## G. [ME — on your approval] Create Jenkins credentials

I'll create 5 credentials via Jenkins script console (or you can click them in UI — I'll give you both options):

| Credential ID | Type | Content |
|---|---|---|
| `github-token` | Secret text | The PAT from section A |
| `nexus-jenkins-ci` | Username+Password | From section D |
| `sonar-token` | Secret text | From section E |
| `shop-deploy-key` | SSH Username+Private Key | From section F (username=`shiv`) |
| `nexus-docker-config` | K8s Secret of type dockerconfigjson | Auto-built from nexus-jenkins-ci |

The `nexus-docker-config` is a K8s secret in the `jenkins` namespace (not a Jenkins credential) — Kaniko mounts it in the pod template.

## H. [YOU] NSG rule on henpot-shop

Azure Portal → VM `henpot-shop` → Networking → Inbound → **Create port rule**:

| Field | Value |
|---|---|
| Source | IP Addresses |
| Source IP addresses | `20.235.153.106` |
| Source port | `*` |
| Destination | Any |
| Destination port | `22` |
| Protocol | TCP |
| Action | Allow |
| Priority | `120` |
| Name | `Allow-SSH-Jenkins` |

This allows the Jenkins deploy stage to SSH in. Your existing SSH rule for home+dev stays.

## I. [ME — on your approval] Install Nexus imagePullSecret on henpot-shop

So the K3s on henpot-shop can pull from `docker.henpot.com`:
1. Create K8s secret `boutique/nexus-pull` of type `kubernetes.io/dockerconfigjson` with the `jenkins-ci` creds
2. Patch the `frontend` ServiceAccount (or deployment) with `imagePullSecrets: [{name: nexus-pull}]`

## J. [ME — on your approval] Create the Jenkins pipeline job

A single **Multibranch Pipeline** job named `online-boutique`:
- Branch source: GitHub, your fork, `github-token` credential
- Build when a change pushed to GitHub + Scan every 5 min (fallback)
- Script path: `Jenkinsfile`

First run will:
- Trigger automatically from your push in section B
- Checkout → test → scan → quality gate → build → push → deploy to henpot-shop → smoke test
- You watch in Blue Ocean at `https://jenkins.henpot.com/blue/organizations/jenkins/online-boutique/activity`

---

## Rollback & safety

- `kubectl rollout undo` runs in `post { failure {} }` — always
- Previous image digest recorded in `prev_image.txt` and archived with every build
- Max 25 builds kept (`buildDiscarder`)
- Kaniko cache → `${REGISTRY_HOST}/online-boutique/_cache`
- No hostPath/privileged containers — Kaniko runs rootless-ish
- SSH key restricted by `from="20.235.153.106"` in authorized_keys
- Nexus docker-hosted deployment policy: `allow_once` (no tag overwrite)

## What stays untouched

- Existing Online Boutique pods keep running with GCR images until first successful deploy
- Prometheus/Grafana untouched
- Henpot-components NSG unchanged (still open — Task #6 pending)
- Your home SSH access unchanged on both VMs
