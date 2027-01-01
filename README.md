# librechat-cloudrun

![GitHub release (latest by date)](https://img.shields.io/github/v/release/thorsphere/librechat-cloudrun)
![GitHub Top Language](https://img.shields.io/github/languages/top/thorsphere/librechat-cloudrun)
![OSS Lifecycle](https://img.shields.io/osslifecycle/thorsphere/librechat-cloudrun)

---

Stateless LibreChat deployment setup optimized for Google Cloud Run with external MongoDB Atlas.

---

Deploy LibreChat on Google Cloud Run with MongoDB Atlas for persistent state
and OpenRouter for model access. Cloud Build builds the image from a pinned
upstream release and bakes in `librechat.yaml`. Cloud Run reads the app secrets,
including the two [Pocket ID](#pocket-id-sign-in) secrets, from Secret Manager
when an instance starts. Keep their values out of Git and the build context.

[Prerequisites](#prerequisites) · [One-time setup](#one-time-setup) ·
[First deployment](#first-deployment) · [Pocket ID sign-in](#pocket-id-sign-in) ·
[Day-2 operations](#day-2-operations) ·
[Atlas network hardening](#hardening-static-egress-to-mongodb-atlas)

---

## Features

- **Pinned LibreChat release**: multi-stage `Dockerfile` builds a fixed
  LibreChat release (`ARG LIBRECHAT_VERSION`); lean runtime image with pruned
  `node_modules` and jemalloc.
- **Cloud Run-native runtime**: `HOST=0.0.0.0`, `/health` startup probe, and
  exec-form `CMD` so SIGTERM reaches node for graceful shutdown.
- **Secret-free configuration**: `librechat.yaml` uses `${ENV_VAR}`
  interpolation; runtime secrets live in GCP Secret Manager and
  are attached as env vars at deploy time.
- **Stateless by design**: users and conversations persist in MongoDB Atlas;
  instance disks are ephemeral and disposable.
- **Push-to-deploy CI/CD**: GitHub Actions builds via Cloud Build and deploys
  to Cloud Run on relevant pushes, authenticated through Workload Identity
  Federation; doc-only changes do not trigger a run.
- **One script, local and CI**: `scripts/deploy.sh` does the same build and
  deploy from a local machine or from the workflow.
- **OpenRouter out of the box**: `librechat.yaml` ships a configured OpenRouter
  endpoint and default models.
- **Documented hardening path**: optional Direct VPC Egress and Cloud NAT with a
  static egress IP shrinks the MongoDB Atlas allow-list to a single address.

---

## How it works

```mermaid
flowchart LR
    push["git push (main)"] --> gha["GitHub Actions"]
    gha --> cb["Cloud Build"]
    cb --> ar["Artifact Registry"]
    ar --> cr["Cloud Run"]
    sm[("Secret Manager")] --> cr
    cr <--> atlas[("MongoDB Atlas")]
```

| Piece | Where it lives |
|---|---|
| LibreChat source | cloned at build time, pinned via `ARG LIBRECHAT_VERSION` in `Dockerfile` |
| App config (endpoint, models) | `librechat.yaml`, baked into the image (no secrets — uses `${ENV_VAR}` interpolation) |
| Secrets | GCP Secret Manager, attached as env vars at deploy time |
| Persistent state (users, chats) | MongoDB Atlas |
| Ephemeral disk | `uploads/`, `logs/` — gone on restart; configure `fileStrategy` for durable files |

---

## Repository layout

| Path | Purpose |
|---|---|
| `Dockerfile` | Multi-stage build of a pinned LibreChat release |
| `librechat.yaml` | LibreChat custom config (OpenRouter endpoint, default models) |
| `cloudbuild.yaml` | Image build spec for Cloud Build |
| `scripts/deploy.sh` | Build + deploy (run locally and by CI) |
| `.github/workflows/deploy.yml` | Deploys to Cloud Run on push to `main` |

---

## Environment variables

**Actions** values live in GitHub repository settings. `scripts/deploy.sh`
maps **Cloud Run secrets** from Secret Manager; non-secret Pocket ID settings
are configured separately on the Cloud Run service.

### GitHub Actions — repository variables

*Settings → Secrets and variables → Actions → Variables.* All four are identifiers, not credentials, so plain repo variables are fine (the trust boundary is the WIF attribute condition that pins the repository):

| Name | Value |
|---|---|
| `GOOGLE_WORKLOAD_PROVIDER` | `projects/${PROJECT_NUM}/locations/global/workloadIdentityPools/github-actions/providers/github` |
| `GOOGLE_SERVICE_ACCOUNT` | `github-actions-deployer@${GOOGLE_PROJECT_ID}.iam.gserviceaccount.com` |
| `GOOGLE_PROJECT_ID` | your GCP project id |
| `GOOGLE_REGION` | e.g. `us-central1` |

> Values are literal strings to paste — GitHub Variables do **not** expand
> `${...}`. Where a value shows `${PROJECT_NUM}` or `${GOOGLE_PROJECT_ID}`,
> substitute your real project number / project id (step 5b prints the exact
> `GOOGLE_SERVICE_ACCOUNT` email).

### Cloud Run — runtime env vars (Secret Manager)

`scripts/deploy.sh` maps all eight secrets below to runtime env vars. Create
them in [step 4](#4-secret-manager). Secret Manager names use the
project-scoped `librechat-` prefix; LibreChat's env var names stay unprefixed.

| Env var | Secret name | Content |
|---|---|---|
| `MONGO_URI` | `librechat-mongo-uri` | full `mongodb+srv://.../librechat` URI (step 1) |
| `OPENROUTER_API_KEY` | `librechat-openrouter-api-key` | OpenRouter API key (referenced by `librechat.yaml` via `${OPENROUTER_API_KEY}`) |
| `CREDS_KEY` | `librechat-creds-key` | `openssl rand -hex 32` (encrypts stored credentials) |
| `CREDS_IV` | `librechat-creds-iv` | `openssl rand -hex 16` |
| `JWT_SECRET` | `librechat-jwt-secret` | `openssl rand -hex 32` |
| `JWT_REFRESH_SECRET` | `librechat-jwt-refresh-secret` | `openssl rand -hex 32` |
| `OPENID_CLIENT_SECRET` | `librechat-pocketid-client-secret` | Client secret from the Pocket ID OIDC client |
| `OPENID_SESSION_SECRET` | `librechat-pocketid-session-secret` | Separate random secret for LibreChat's OIDC session (`openssl rand -hex 32`) |

For additional runtime settings, use `gcloud run services update` with
`--update-env-vars` for plain values or `--update-secrets` for Secret Manager
references. Neither requires a rebuild. Add any extra secret mappings that
must survive scripted deploys to `--set-secrets` in `scripts/deploy.sh`, which
replaces the service's secret mappings on each deploy.

### Baked into the image (Dockerfile `ENV`)

| Name | Value | Note |
|---|---|---|
| `NODE_ENV` | `production` | runs LibreChat in production mode |
| `HOST` | `0.0.0.0` | **required** — LibreChat defaults to `localhost`, which breaks Cloud Run health checks |
| `PORT` | `8080` | default for local runs; Cloud Run injects its own `PORT` and LibreChat reads it |
| `TRUST_PROXY` | `1` | **required** — trusts Cloud Run's HTTPS reverse proxy hop (needed for client IPs and OIDC callbacks; v0.9.0+ defaults to `0`) |

### Optional overrides for `scripts/deploy.sh`

| Name | Default | Purpose |
|---|---|---|
| `GOOGLE_PROJECT_ID` | current gcloud project | GCP project |
| `GOOGLE_REGION` | `us-central1` | Cloud Run / Artifact Registry region |
| `SERVICE` | `librechat` | Cloud Run service name |
| `AR_REPO` | `librechat` | Artifact Registry repository |
| `IMAGE_NAME` | `librechat` | image name |
| `TAG` | git short SHA | image tag |

---

## Prerequisites

- A GCP project with billing. This guide works two ways to choose from:
  - **CLI (`gcloud`)**: every step is shown as a command. Install the
    [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) and
    authenticate:

    ```bash
    gcloud auth login
    gcloud config set project your-gcp-project
    ```

  - **GCP Console (manual)**: use the browser for cloud setup and generate
    secret values locally with `openssl`. Each setup
    step that shows `gcloud` commands also has an **"Or manually in the GCP
    Console"** walkthrough right below it, follow those instead. Two numbers
    appear throughout the console steps: the **project id** and the **project
    number** (console: *IAM & Admin → Settings*). The first deploy itself can
    also be done without `gcloud` by pushing to `main` and letting GitHub
    Actions run it.

- A MongoDB Atlas cluster and an OpenRouter API key.
- This repository pushed to GitHub (needed for the CI deploy path).

CLI users: set these once per shell; the commands below use them (console
users just note the values, `PROJECT_NUM` is the project number from
*IAM & Admin → Settings*):

```bash
export GOOGLE_PROJECT_ID=your-gcp-project
export GOOGLE_REGION=us-central1
export PROJECT_NUM=$(gcloud projects describe "$GOOGLE_PROJECT_ID" --format='value(projectNumber)')
```

---

## One-time setup

### 1. MongoDB Atlas

1. **Database user**: *Database Access → Add New Database User* → password auth. Grant `readWrite` on the `librechat` database only.
2. **Network access**: Cloud Run's default egress IPs are dynamic. For production, set up [static egress](#hardening-static-egress-to-mongodb-atlas) and allow-list only the reserved IP. For a temporary test without static egress, *Network Access → IP Access List* can allow `0.0.0.0/0`, which exposes the Atlas endpoint to the internet. Remove that entry once static egress is working.
3. **Final connection string** — append the database name and URL-encode the password (`@`→`%40`, `/`→`%2F`, `#`→`%23`, `+`→`%2B`):

   ```
  mongodb+srv://USER:PASS@YOUR_CLUSTER.mongodb.net/librechat
   ```

   Without the `/librechat` path, Mongoose silently falls back to a database named `test`.

> **The M0 free tier is sufficient.**
>
> Database users and IP access lists are
> project-level security features available on *every* tier — the free cluster's
> missing "configuration" options (fixed 512 MB storage, no backups, no VPC
> peering) don't affect this setup. Only true private connectivity (VPC Peering
> / PrivateLink) needs a paid tier (M10+); the Direct VPC Egress + Cloud NAT
> option in [Hardening](#hardening-static-egress-to-mongodb-atlas) works on any
> tier (allow-list the NAT's static IPs instead of `0.0.0.0/0`).

### 2. Enable the APIs

```bash
gcloud services enable --project "$GOOGLE_PROJECT_ID" \
  run.googleapis.com artifactregistry.googleapis.com \
  cloudbuild.googleapis.com secretmanager.googleapis.com \
  iamcredentials.googleapis.com
```

Or manually in the **GCP Console**: open *APIs & Services → Library*
([console.cloud.google.com/apis/library](https://console.cloud.google.com/apis/library)),
select the project at the top, search each API by its console name, and click
**Enable**:

| gcloud identifier | Console name |
|---|---|
| `run.googleapis.com` | Cloud Run Admin API |
| `artifactregistry.googleapis.com` | Artifact Registry API |
| `cloudbuild.googleapis.com` | Cloud Build API |
| `secretmanager.googleapis.com` | Secret Manager API |
| `iamcredentials.googleapis.com` | IAM Service Account Credentials API |

(Enabling APIs needs Owner/Editor or `roles/serviceusage.serviceUsageAdmin`
on the project, a greyed-out **Enable** button means missing permission.)

### 3. Artifact Registry (image repository)

```bash
gcloud artifacts repositories create librechat \
  --repository-format=docker --location "$GOOGLE_REGION" --project "$GOOGLE_PROJECT_ID"

# Use the same Cloud Build region as builds submit (global unless builds/region is configured).
gcloud builds get-default-service-account --project "$GOOGLE_PROJECT_ID"

# Replace BUILD_SA with the email printed above.
gcloud artifacts repositories add-iam-policy-binding librechat \
  --project "$GOOGLE_PROJECT_ID" --location "$GOOGLE_REGION" \
  --member="serviceAccount:BUILD_SA" \
  --role="roles/artifactregistry.writer"
```

Or manually in the **GCP Console** — two parts:

**Create the repository** — open *Artifact Registry*,
select the project, click **+ CREATE REPOSITORY**, and set:

- Name: `librechat`
- Format: **Docker**
- Location type: **Region** — the same region as `GOOGLE_REGION` (e.g. `us-central1`)
- Mode: **Standard**; encryption: Google-managed (both are defaults)

**Grant Cloud Build push access**: identify the default build service account
under *Cloud Build → Settings*. In *Artifact Registry*, open the `librechat`
repository and grant that account **Artifact Registry Writer** on the repository.

> Depending on project and organization settings, Cloud Build can use the
> Compute Engine default service account or the legacy Cloud Build service
> account. Don't grant the role to the Cloud Build **service agent**. If the
> build account lacks access to source or logs, see
> [Cloud Build's service account setup guide](https://cloud.google.com/build/docs/securing-builds/configure-access-for-cloud-build-service-account).

> **Cost tip with cleanup policies:**
>
> Every deploy pushes a new image and Artifact
> Registry bills for stored data. On the repository's *Policies* tab
> (*Artifact Registry → repository → Policies → **Add cleanup policy***),
> consider adding two policies to keep the repo small:
> **"Keep 5 most recent versions"** (keep by count: 5) and
> **"Cleanup untagged older than 7d"** (tag status: untagged, age: 7 days).
> This keeps the last ~5 deploys as Cloud Run rollback targets and auto-prunes
> everything else.

<a id="4-secret-manager-the-6-app-secrets"></a>

### 4. Secret Manager

Create all eight secrets before deploying with `scripts/deploy.sh`. The script
always references both Pocket ID secrets, even if OIDC sign-in has not been
enabled yet. Create the [Pocket ID OIDC client](#pocket-id-sign-in) first to
obtain its client secret. On an existing deployment, create only missing
secrets; do not regenerate existing credentials or signing secrets.

| Secret | Content |
|---|---|
| `librechat-mongo-uri` | full `mongodb+srv://...` URI from step 1 |
| `librechat-openrouter-api-key` | your OpenRouter API key |
| `librechat-creds-key` | `openssl rand -hex 32` (encrypts stored credentials) |
| `librechat-creds-iv` | `openssl rand -hex 16` |
| `librechat-jwt-secret` | `openssl rand -hex 32` |
| `librechat-jwt-refresh-secret` | `openssl rand -hex 32` |
| `librechat-pocketid-client-secret` | Client secret from Pocket ID |
| `librechat-pocketid-session-secret` | `openssl rand -hex 32` (generate separately from the JWT secrets) |

Create each and add its first version:

```bash
create_secret() {
  gcloud secrets create "$1" --replication-policy=automatic --project "$GOOGLE_PROJECT_ID"
  printf '%s' "$2" | gcloud secrets versions add "$1" --data-file=- --project "$GOOGLE_PROJECT_ID"
}

read -r -s -p 'MongoDB Atlas URI: ' mongo_uri; printf '\n'
read -r -s -p 'OpenRouter API key: ' openrouter_key; printf '\n'
create_secret librechat-mongo-uri          "$mongo_uri"
create_secret librechat-openrouter-api-key "$openrouter_key"
unset mongo_uri openrouter_key
create_secret librechat-creds-key          "$(openssl rand -hex 32)"
create_secret librechat-creds-iv           "$(openssl rand -hex 16)"
create_secret librechat-jwt-secret         "$(openssl rand -hex 32)"
create_secret librechat-jwt-refresh-secret "$(openssl rand -hex 32)"

# Read the Pocket ID client secret without echoing it or storing it in shell history.
read -r -s -p 'Pocket ID OIDC client secret: ' pocketid_client_secret; printf '\n'
# Store the provider-issued client secret and discard the temporary shell variable.
create_secret librechat-pocketid-client-secret "$pocketid_client_secret"
unset pocketid_client_secret
# Generate a separate secret for LibreChat's OIDC session.
create_secret librechat-pocketid-session-secret "$(openssl rand -hex 32)"
```

Then let the **Cloud Run runtime service account** read them (it needs this to receive them as env vars — without it the service fails at startup):

```bash
# Include both Pocket ID secrets in the runtime service account's per-secret grants.
for s in librechat-mongo-uri librechat-openrouter-api-key librechat-creds-key librechat-creds-iv librechat-jwt-secret librechat-jwt-refresh-secret librechat-pocketid-client-secret librechat-pocketid-session-secret; do
  gcloud secrets add-iam-policy-binding "$s" --project "$GOOGLE_PROJECT_ID" \
    --member="serviceAccount:${PROJECT_NUM}-compute@developer.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"
done
```

Or manually in the **GCP Console** in two parts:

**Create the secrets**: open *Secret Manager*,
click **+ CREATE SECRET**, set the name (must match the table above, e.g.
`librechat-mongo-uri`), paste the value, leave replication as *Google-managed* → **CREATE**.
Repeat for all eight secrets. For the five generated values, run `openssl rand -hex 32`
(`-hex 16` for `librechat-creds-iv`) in a terminal and paste the output.

**Grant access**: open each secret → *Permissions* tab → **+ GRANT ACCESS** →
principal `PROJECT_NUM-compute@developer.gserviceaccount.com` → role
**Secret Manager Secret Accessor** → **SAVE**. Repeat per secret (the CLI loop
above does all eight at once). If the Cloud Run service uses a custom runtime
service account, grant access to that account instead.

> **Don't be confused by "Editor (Legacy)"**
>
> On the secret's Permissions tab:
> the Default compute service account already shows an inherited project-level
> *Editor (Legacy)* grant, but among the basic roles only `roles/owner` includes
> `secretmanager.versions.access`, `roles/editor` and `roles/viewer` do **not**. The
> explicit **Secret Manager Secret Accessor** grant above is therefore
> mandatory without it the revision fails at startup with *Permission denied
> on secret*.

> `scripts/deploy.sh` attaches these exact secret names to the service. If you rename one, update the `--set-secrets` list there too.

### 5. GitHub Actions deployer (Workload Identity Federation)

No long-lived JSON keys: GitHub's OIDC token is exchanged for short-lived credentials, restricted to this one repository.

```bash
# 5a. Pool + provider (replace OWNER/REPO with your GitHub owner/repo)
gcloud iam workload-identity-pools create github-actions \
  --location=global --project "$GOOGLE_PROJECT_ID" --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc github \
  --workload-identity-pool=github-actions --location=global --project "$GOOGLE_PROJECT_ID" \
  --display-name="GitHub" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository,attribute.repository_owner=assertion.repository_owner" \
  --attribute-condition="assertion.repository=='OWNER/REPO'"

# 5b. Deployer service account + allow GitHub to impersonate it
gcloud iam service-accounts create github-actions-deployer \
  --project "$GOOGLE_PROJECT_ID" --display-name="GitHub Actions deployer (LibreChat)"

DEPLOYER_SA="github-actions-deployer@${GOOGLE_PROJECT_ID}.iam.gserviceaccount.com"

gcloud iam service-accounts add-iam-policy-binding "$DEPLOYER_SA" \
  --project "$GOOGLE_PROJECT_ID" --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUM}/locations/global/workloadIdentityPools/github-actions/attribute.repository/OWNER/REPO"

# 5c. What the deployer may do
for role in roles/run.admin roles/cloudbuild.builds.editor \
            roles/serviceusage.serviceUsageConsumer roles/storage.admin; do
  gcloud projects add-iam-policy-binding "$GOOGLE_PROJECT_ID" \
    --member="serviceAccount:${DEPLOYER_SA}" --role="$role"
done

# Allow the deployer to read the image being deployed.
gcloud artifacts repositories add-iam-policy-binding librechat \
  --project "$GOOGLE_PROJECT_ID" --location "$GOOGLE_REGION" \
  --member="serviceAccount:${DEPLOYER_SA}" --role="roles/artifactregistry.reader"

# Allow the deployer to attach the default Cloud Run runtime identity.
gcloud iam service-accounts add-iam-policy-binding \
  "${PROJECT_NUM}-compute@developer.gserviceaccount.com" \
  --project "$GOOGLE_PROJECT_ID" --role="roles/iam.serviceAccountUser" \
  --member="serviceAccount:${DEPLOYER_SA}"
```

Or manually in the **GCP Console** — three parts:

**5a. Pool + provider** — open *IAM & Admin → Workload Identity Federation* →
**CREATE POOL** (name `github-actions`), then in the pool →
**ADD PROVIDER** → **OpenID Connect (OIDC)**: provider name `github`, issuer URL
`https://token.actions.githubusercontent.com`, and under *Provider attributes*
set the mapping:
- `google.subject=assertion.sub`
- `attribute.actor=assertion.actor`
- `attribute.repository=assertion.repository`
- `attribute.repository_owner=assertion.repository_owner`

plus the attribute condition `assertion.repository=='OWNER/REPO'` (replace
OWNER/REPO with your GitHub owner/repo). Unmapped claims can never be used in
IAM conditions or bindings later, so keep the full standard set — `actor` and
`repository_owner` enable future per-user or per-organization restrictions.

**5b. Deployer SA + impersonation** — open *IAM & Admin → Service Accounts* →
**CREATE SERVICE ACCOUNT** (ID `github-actions-deployer`; skip the optional role
grants in the wizard — 5c adds them). Then on the new account's *Principals with access* tab →
**+ GRANT ACCESS** → paste the principal
`principalSet://iam.googleapis.com/projects/${PROJECT_NUM}/locations/global/workloadIdentityPools/github-actions/attribute.repository/OWNER/REPO`
and pick role **Workload Identity User** → **SAVE**.

**5c. Project roles** — open *IAM & Admin → IAM*. A brand-new SA has zero role
bindings, so `github-actions-deployer@${GOOGLE_PROJECT_ID}.iam.gserviceaccount.com`
does not appear in the principal list yet — expected. Click **+ GRANT ACCESS**
(no need to find the account): paste the email into *New principals*, it
resolves although it is not listed, then grant **Cloud Run Admin**, **Cloud
Build Editor**, **Service Usage Consumer**, and **Storage Admin**. In Artifact
Registry, grant the deployer **Artifact Registry Reader** on the `librechat`
repository. Then open the Cloud Run runtime account in *IAM & Admin → Service
Accounts* and grant the deployer **Service Account User** on that account.

> **Role cheat-sheet** (which role does what):
>
> | Role | Needed for |
> |---|---|
> | Cloud Run Admin | `gcloud run deploy` + service describe |
> | Artifact Registry Reader | read the image being deployed |
> | Cloud Build Editor | `gcloud builds submit` (starts the build) |
> | Service Usage Consumer | use enabled project services (`serviceusage.services.use`) |
> | Storage Admin | bootstrap the default Cloud Build staging bucket and upload source |
> | Service Account User | deploy with the runtime service account |
>
> `gcloud builds submit` uploads the source as the *deployer* account, not the
> build account. If the default staging bucket already exists, prefer scoped
> access to the required Cloud Build buckets over project-wide Storage Admin.
> The build account pushes the image (step 3); the runtime account reads the
> secret values (step 4). Neither requires granting the deployer direct
> access to the secret values or Artifact Registry write access.

Note: the *Service Accounts* page's permissions control access **to** the SA
(who may impersonate it), not project roles **for** it. Grant project-level
roles on the IAM page and account-level roles on the target service account.

### 6. GitHub repository configuration

*Settings → Secrets and variables → Actions → Variables*, add these four (values from step 5); no repository secrets are needed:

| Variable | Value |
|---|---|
| `GOOGLE_WORKLOAD_PROVIDER` | `projects/${PROJECT_NUM}/locations/global/workloadIdentityPools/github-actions/providers/github` |
| `GOOGLE_SERVICE_ACCOUNT` | `github-actions-deployer@${GOOGLE_PROJECT_ID}.iam.gserviceaccount.com` |
| `GOOGLE_PROJECT_ID` | your project id |
| `GOOGLE_REGION` | `us-central1` (or your region) |

---

## First deployment

If the new service must reach Atlas only through a static IP, follow the
[initial deployment with static egress](#3-attach-the-vpc-to-the-cloud-run-service)
instructions before deploying.

Either run the script by hand:

```bash
./scripts/deploy.sh
```

or push to `main` with a change to `Dockerfile`, `librechat.yaml`,
`cloudbuild.yaml`, `scripts/**`, or the deploy workflow. After completing
steps 1–6, use **Actions → deploy → Run workflow** to deploy without a matching
push. A README-only push does not deploy. Both deployment paths build an image
and deploy to the live Cloud Run service; neither is a dry run.

When it finishes:

1. Open the URL printed by `scripts/deploy.sh` (in the Actions log for CI).
  The script allows unauthenticated Cloud Run access; LibreChat handles user
  sign-in.
2. **Open registration only while creating the first account.** Set
  `ALLOW_REGISTRATION=true` in the Cloud Run container's environment variables
  (a new revision, no rebuild), or run:

   ```bash
   gcloud run services update librechat --project "$GOOGLE_PROJECT_ID" \
     --region "$GOOGLE_REGION" --update-env-vars ALLOW_REGISTRATION=true
   ```

3. **Register — the first account becomes the admin.**
4. **Close registration immediately** by setting `ALLOW_REGISTRATION=false`
  in the same place. While registration is open, anyone who can reach the URL
  can sign up, so run these steps before sharing it:

   ```bash
   gcloud run services update librechat --project "$GOOGLE_PROJECT_ID" \
     --region "$GOOGLE_REGION" --update-env-vars ALLOW_REGISTRATION=false
   ```

5. Pick the *OpenRouter* endpoint; the default models come from `librechat.yaml`.

---

## Pocket ID sign-in

1. In Pocket ID, create a **confidential OIDC client** (leave **Public Client**
  off). Register `https://chat.example.com/oauth/openid/callback`, replacing
  `https://chat.example.com` with the actual LibreChat URL. If the final URL
  is not known yet, update the callback after the first Cloud Run deployment.
  For invite-only access, restrict the client to the intended Pocket ID group
  before enabling OIDC registration.
2. Before pushing a deployment change to `main` or running the workflow, make
  sure both Pocket ID secrets from [step 4](#4-secret-manager) have enabled
  versions and the Cloud Run runtime service account can read them.
  `scripts/deploy.sh` injects them as `OPENID_CLIENT_SECRET` and
  `OPENID_SESSION_SECRET` on every deployment. Do not put their values in
  GitHub Actions or `librechat.yaml`.
3. In **Cloud Run → LibreChat → Edit & deploy new revision → Variables &
  Secrets**, set these **non-secret** runtime variables. If the current
  revision does not yet have the two Pocket ID secret references, add them
  there using the [runtime mappings](#cloud-run--runtime-env-vars-secret-manager).
  The deploy script leaves plain runtime variables in place. These changes
  require a new revision, not an image rebuild.

  | Variable | Value |
  |---|---|
  | `DOMAIN_CLIENT` and `DOMAIN_SERVER` | LibreChat's HTTPS URL, without a trailing slash (e.g. `https://chat.example.com`) |
  | `OPENID_ISSUER` | Exact `issuer` value from Pocket ID's `/.well-known/openid-configuration`, not the discovery URL itself |
  | `OPENID_CLIENT_ID` | Client ID from Pocket ID |
  | `OPENID_CALLBACK_URL` | `/oauth/openid/callback` |
  | `OPENID_SCOPE` | `openid profile email` (one space-separated value, without quotes) |
  | `OPENID_BUTTON_LABEL` | `Sign in with Pocket ID` |
  | `ALLOW_SOCIAL_LOGIN` | `true` |
  | `ALLOW_SOCIAL_REGISTRATION` | `true` to let authorized Pocket ID users create a LibreChat account on first sign-in |

4. Test sign-in in a private browser window. Cloud Run must be able to reach
  the Pocket ID issuer over HTTPS, and LibreChat's callback must remain
  reachable without Cloud Run IAM authentication. `ALLOW_REGISTRATION=false`
  can stay in place to block password sign-ups. Keep password login enabled
  until you have verified admin access: LibreChat `v0.8.9` does not link an
  existing password account to Pocket ID by matching its email address. For
  Pocket ID–only login, set `ALLOW_EMAIL_LOGIN=false` after testing.

---

## Day-2 operations

**Rotate the OpenRouter key** — no rebuild needed:

```bash
read -r -s -p 'New OpenRouter API key: ' openrouter_key; printf '\n'
printf '%s' "$openrouter_key" | gcloud secrets versions add librechat-openrouter-api-key --data-file=- --project "$GOOGLE_PROJECT_ID"
unset openrouter_key
gcloud run services update librechat --project "$GOOGLE_PROJECT_ID" \
  --region "$GOOGLE_REGION" --revision-suffix="key-$(date -u +%Y%m%d%H%M%S)" \
  --update-secrets=OPENROUTER_API_KEY=librechat-openrouter-api-key:latest
```

Cloud Run reads `:latest` when each instance starts; already-running
instances do not pick up changes. Verify the new revision is serving traffic
and can call OpenRouter before revoking the old key.

**Add another user** — for Pocket ID, grant the user access to the OIDC client
and allow first-time OIDC registration as described in [Pocket ID sign-in](#pocket-id-sign-in).
For password accounts, repeat the open → sign up → close registration sequence
from [First deployment](#first-deployment).

**Change config or models** — edit `librechat.yaml`, push to `main`. CI rebuilds, since config is baked into the image.

**Upgrade LibreChat** — bump `ARG LIBRECHAT_VERSION` in `Dockerfile` and update `version:` in `librechat.yaml` only if the target release expects a newer config schema version (check `librechat.example.yaml` at that upstream tag), then push.

**Logs**:

```bash
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="librechat"' \
  --project "$GOOGLE_PROJECT_ID" --limit=50
```

---

<a id="hardening-private-egress-to-mongodb-atlas"></a>

## Hardening: static egress to MongoDB Atlas

Cloud Run's default egress IPs are dynamic. To restrict Atlas's allow-list to
a single fixed IP, route the
container's traffic through your own VPC with **Direct VPC Egress** and a
**Cloud NAT** that owns a static IP:

```mermaid
flowchart LR
    cr["Cloud Run (librechat)"] -- "Direct VPC Egress (all-traffic)" --> subnet[["VPC subnet (private)"]]
    subnet --> nat["Cloud NAT (static IP)"]
    nat -- "TLS, public internet" --> atlas[("MongoDB Atlas M0<br/>allow-list: NAT IP + admin /32")]
```

> **What this does and doesn't do.** The Atlas endpoint stays public; what
> changes is *who can reach it*. Only the NAT's static IP (plus whatever else
> you allow-list). The connection is TLS-encrypted either way. True private
> connectivity (VPC Peering / Private Service Connect) requires the paid M10+
> tier (see the M0 note in step 1).

**One extra API.** Besides the APIs from step 2, this section needs the
**Compute Engine API** (`compute.googleapis.com`), because VPC networks, Cloud Router,
Cloud NAT and static IPs all belong to this API. Direct VPC Egress itself is covered
by the Cloud Run API. Enable it once:

```bash
gcloud services enable compute.googleapis.com --project "$GOOGLE_PROJECT_ID"
```

Or manually in the **GCP Console**: *APIs & Services → Library* → search
**Compute Engine API** → **Enable** (the console also offers an *Enable* button
when you first open *VPC network*).

**No firewall rules needed.** A fresh custom-mode VPC comes with exactly two
implied rules: *allow all egress* and *deny all ingress*. Everything here is
outbound, the container dials Atlas and OpenRouter, while
ingress (users, Cloud Run's health probes) arrives through Google's front end
and never touches the VPC. Even `mongodb+srv://` name resolution is unaffected.

### 1. VPC network + subnet

One small subnet in the service's region (direct VPC egress assigns one IP per
instance — size the range for your `--max-instances`):

```bash
gcloud compute networks create librechat-vpc \
  --subnet-mode=custom --project "$GOOGLE_PROJECT_ID"

gcloud compute networks subnets create librechat-egress \
  --network=librechat-vpc --region "$GOOGLE_REGION" --range=10.0.0.0/24 \
  --project "$GOOGLE_PROJECT_ID"
```

Or manually in the **GCP Console**: *VPC network → VPC networks → CREATE VPC
NETWORK* (custom mode) called `librechat-vpc` → add one subnet named `librechat-egress` in
`GOOGLE_REGION` with an unused private range (e.g. `10.0.0.0/24`).

### 2. Static IP + Cloud NAT

```bash
# The single fixed egress IP — this is what Atlas will allow-list (step 4).
gcloud compute addresses create librechat-egress-ip \
  --region "$GOOGLE_REGION" --project "$GOOGLE_PROJECT_ID"

# Router, then NAT using only the reserved IP.
gcloud compute routers create librechat-router \
  --network=librechat-vpc --region "$GOOGLE_REGION" --project "$GOOGLE_PROJECT_ID"

gcloud compute routers nats create librechat-nat \
  --router=librechat-router --region "$GOOGLE_REGION" --project "$GOOGLE_PROJECT_ID" \
  --nat-external-ip-pool=librechat-egress-ip --nat-all-subnet-ip-ranges
```

Or manually in the **GCP Console**: *VPC network → IP addresses → RESERVE
EXTERNAL STATIC ADDRESS* — name `librechat-egress-ip`, IP version **IPv4**,
Network Service Tier **Premium** (the default), Type **Regional** (not Global),
Region `GOOGLE_REGION`, Source **None (Google external IP address pool)**,
Attached to **None** (the NAT claims it below; this address never attaches to a
VM — the list will later show *In use by Cloud NAT*). Then *Network
Connectivity → Cloud Router → CREATE ROUTER* — name `librechat-router`,
Network the network from step 1, Region `GOOGLE_REGION`; then on
that router *NAT → ADD NAT* — gateway name `librechat-nat`, NAT type
**Public**, *Cloud NAT IP addresses* → **Manual**, *IP address 1* =
`librechat-egress-ip`, source subnets at their default *All primary and
secondary IP ranges*, everything else at defaults.

### 3. Attach the VPC to the Cloud Run service

Atlas resolves to public IPs, so the egress mode must be **`all-traffic`** —
`private-ranges-only` would bypass the NAT for exactly the traffic you want to
control. The subnet must be in the service's region (`$GOOGLE_REGION`):

```bash
gcloud run services update librechat --project "$GOOGLE_PROJECT_ID" --region "$GOOGLE_REGION" \
  --network=librechat-vpc --subnet=librechat-egress --vpc-egress=all-traffic
```

Or manually in the **GCP Console**: *Cloud Run → Services → librechat →
Networking* tab → *Connect to a VPC for outbound traffic* → *Network* the VPC
from step 1, *Traffic routing* **Route all traffic to the VPC** → deploy the revision.

For a **new service** that must use static egress from the start, first
allow-list the reserved IP in Atlas (step 4). For the initial deploy, run a
local copy of `scripts/deploy.sh` from `scripts/` with
`--network=librechat-vpc --subnet=librechat-egress --vpc-egress=all-traffic`
added to its `gcloud run deploy` command. The VPC attachment persists on
subsequent deploys, so there is no need to commit that change. **All** container
egress, including OpenRouter API calls, now goes through Cloud NAT.

### 4. Tighten the Atlas allow-list

In *Network Access → IP Access List*:

1. **Add IP Address**: the reserved IP (find it with
   `gcloud compute addresses describe librechat-egress-ip --region "$GOOGLE_REGION" --format='value(address)'`), and wait for it to turn **Active**.
2. **Delete** the `0.0.0.0/0` entry, if any.

If you later allocate a second static IP for NAT redundancy, add it to the
allow-list too.

### Costs & caveats

- **Direct VPC Egress itself has no hourly charge.** What remains
  are Cloud NAT gateway and per-GiB processing fees and the static IP.
- The NAT becomes a dependency of every DB connection: if it or the VPC
  attachment is misconfigured, revisions fail the startup probe with the
  MongoDB connect error (the container exits before `/health` ever answers).
- A VPC in the **same project** needs no extra IAM beyond `roles/run.admin`; a
  **Shared VPC** (host project) additionally needs `compute.networkUser` for
  Cloud Run's service agent.

---

## Known Limitations

- **Ephemeral filesystem**: `uploads/`, `logs/` and similar local writes die
  with the instance. Conversations live in MongoDB Atlas, but uploaded files do
  not: configure an external `fileStrategy` (S3 and others) in `librechat.yaml`
  if users need durable file storage.
- **No database backups on the free tier**: Atlas M0 has no backups; deleting
  or corrupting the cluster loses all chat history. Export regularly or move to
  a paid Atlas tier if that matters.
- **First registered user becomes admin**: upstream LibreChat behavior. While
  `ALLOW_REGISTRATION=true`, anyone who reaches the URL can sign up, so the
  open → register → close steps in *First deployment* is a manual gate.
- **Config changes require a rebuild**: `librechat.yaml` is baked into the
  image, so any config or model change triggers the full Cloud Build
  (~20–25 minutes cold; `cloudbuild.yaml` configures no layer caching). Only
  secret and env-var changes are fast (new revision within seconds).
- **The Atlas test setup allows connections from any IP**: the optional
  `0.0.0.0/0` entry exposes the Atlas endpoint to the whole internet; TLS and
  authentication still apply. The
  [hardening steps](#hardening-static-egress-to-mongodb-atlas) restrict access
  to one static IP, but only Atlas M10+ offers truly private connectivity.
- **Single region, extra egress dependency**: one Cloud Run service in one
  region; no multi-region failover. After *Hardening*, the Cloud NAT is an
  additional single point of failure for all outbound traffic (Atlas and
  OpenRouter).
- **Stop sequences are dropped on the OpenRouter endpoint**: `librechat.yaml`
  sets `dropParams: ["stop"]` because several models behind OpenRouter reject
  the `stop` parameter; prompts that rely on stop sequences won't get them.

---

## ⚖️ License & Commercial Usage

Required Notice: Copyright (c) 2026 thorsphere (https://thorsphere.com)

This project is publicly available under the [PolyForm Noncommercial License 1.0.0](LICENSE.md) (`PolyForm-Noncommercial-1.0.0`). That license permits noncommercial purposes and certain uses by qualifying organizations. If your intended use is not permitted by the public license, contact thorsphere for a separate license.

### 💼 Commercial Licensing & Inquiries

To purchase a commercial license or discuss custom terms, please reach out directly:

- 📩 **Contact:** business at thorsphere dot com
- 💬 **Response Time:** Usually within a couple of business days.

*Please include your company name and a brief overview of your use case so I can provide the right licensing details.*
