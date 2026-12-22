# Engineering & AI Collaboration Guidelines

## 🎯 Architecture & Intent
- **Context:** LibreChat runs on disposable Cloud Run instances. Users and
  conversations persist in MongoDB Atlas; OpenRouter provides the models.
- **Layout:** `Dockerfile` (multi-stage image build) · `librechat.yaml`
  (LibreChat config, baked into the image) · `cloudbuild.yaml` (image build
  spec) · `scripts/deploy.sh` (build + deploy) · `.github/workflows/deploy.yml`
  (CI/CD) · [README.md](README.md) (canonical setup & ops guide, link to it, do not
  duplicate it here).
- **Tooling:** This repo contains deployment configuration, not a Node
  project. Do not add a root `package.json` or run `npm install` here.
  LibreChat source is cloned at build time from `LibreChat-AI/LibreChat` at a
  pinned tag; no application code is vendored. GCP surface: Cloud Run, Cloud
  Build, Artifact Registry, Secret Manager; GitHub Actions authenticates via
  Workload Identity Federation (no service-account keys).
- **Configuration:** Cloud Run receives app secrets as env vars from Secret
  Manager. Keep credentials out of Git and Docker build contexts, including
  local `.env` files used for runtime testing. Keep `librechat.yaml` secret-free
  and reference credentials with `${ENV_VAR}` interpolation.

---

## 🤖 AI Agent Instructions
When generating code, refactoring, or planning tasks, you MUST adhere to these technical constraints:

### 1. Coding Style
- **File header:** Use the thorsphere copyright notice and
  `SPDX-License-Identifier: PolyForm-Noncommercial-1.0.0` in source files
  that support comments. Preserve required first lines such as a Bash shebang
  or Dockerfile `# syntax=` directive; place the notice after them.
- **Atomic lines:** Comment each added or changed line that carries behavior
  of its own (a call, assignment, branch, or return). Scaffolding lines do not
  need comments. Use preceding comments where inline comments would break syntax.
- **Naming prefixes:** identifiers in shared, project-scoped namespaces
  (Secret Manager, IAM) carry an owning-service prefix (`librechat-` for the
  app's secrets, `github-actions-` for the CI deployer). Names scoped to a
  single container or repo stay unprefixed; GCP tooling env vars use
  `GOOGLE_` (the full conventions are listed in §2). Apply the same pattern
  to any new resource.

---

### 2. Deliberate Design Decisions — do NOT "fix" these
- **`HOST=0.0.0.0` in the Dockerfile:** LibreChat defaults to `localhost`,
  which is unreachable by Cloud Run's ingress and probes.
- **Verify both version pins when upgrading:** `ARG LIBRECHAT_VERSION` in
  `Dockerfile` is the upstream release tag; `version:` in `librechat.yaml` is
  the config schema version, not the release tag. Check the schema for the
  target release and update it if needed. Change the Node base image only
  when the target release's upstream Dockerfile does.
- **`GOOGLE_` env prefix convention:** GCP-related env vars are `GOOGLE_*`
  (`GOOGLE_PROJECT_ID`, `GOOGLE_REGION`, ...) — never `GCP_*`. The deployer
  service-account id is `github-actions-deployer`. The WIF provider and SA go
  in GitHub repo *variables*, not secrets (identifiers, not credentials; the
  trust boundary is the WIF attribute condition pinning the repo).
- **Secret names are a cross-file contract:** `librechat-mongo-uri`,
  `librechat-openrouter-api-key`, `librechat-creds-key`, `librechat-creds-iv`,
  `librechat-jwt-secret`, `librechat-jwt-refresh-secret`,
  `librechat-pocketid-client-secret`, `librechat-pocketid-session-secret`
  (Secret Manager, `librechat-` prefix = names are project-scoped) map 1:1 to
  `MONGO_URI`, `OPENROUTER_API_KEY`, `CREDS_KEY`, `CREDS_IV`, `JWT_SECRET`,
  `JWT_REFRESH_SECRET`, `OPENID_CLIENT_SECRET`, `OPENID_SESSION_SECRET`
  (env vars, fixed by LibreChat) across `scripts/deploy.sh` and the README.
  Rename = edit both (and this entry). See [Pocket ID sign-in](README.md#pocket-id-sign-in).
- **Config is baked, not mounted:** `librechat.yaml` is `COPY`-ed into the
  image and config changes require a rebuild. This deployment does not use
  volume mounts.
- **Exec-form `CMD ["node", "api/server/index.js"]`:** no npm wrapper, so
  Cloud Run's SIGTERM reaches node directly for graceful shutdown.
- **Keep the shallow clone's `.git` in the runtime image:** LibreChat uses it
  to resolve its version for Settings → About.
- **`dropParams: ["stop"]` on the OpenRouter endpoint:** several models behind
  OpenRouter reject the `stop` parameter.
- **Ephemeral filesystem is accepted:** `uploads/`, `logs/` die with the
  instance; durable files need an external `fileStrategy`. Do not add local
  persistence workarounds.
- **"First registered user becomes admin"** is upstream LibreChat behavior —
  not a misconfiguration.
- **GCP setup is manual by design:** the project is configured by hand in the
  console or CLI. Follow [README setup steps 1–6](README.md#one-time-setup);
  do not add setup automation.

### 3. Build & Validation
There is no local application test suite. Run the relevant non-deploying
check for the files changed:

```bash
bash -n scripts/deploy.sh   # shell syntax
docker build --check .      # Dockerfile lint (BuildKit)
```

- For documentation-only changes, check Markdown links and run `git diff --check`.
- Do not run `scripts/deploy.sh` or manually dispatch the workflow for local
  validation. Both build and deploy to live GCP infrastructure.
- Automatic deploys require a push to `main` that matches the path filter in
  [the deploy workflow](.github/workflows/deploy.yml). Documentation-only
  pushes do not match. Manual dispatch does not use that filter.

---

## 🛠️ Human Review & Hardening Process
All AI-generated code requires human review, hardening, and optimization before
submission. This applies to internal development; see [CONTRIBUTING.md](CONTRIBUTING.md)
for the external contribution policy.
