# Demo on `demo.atlaslearning.ae`

This folder contains **everything that exists only for the sales demo**. The product
(`src/`, `scripts/`, `web/`, `deploy/prod/`) does not depend on it, and the production image does
not include it.

| File | Role |
|---|---|
| `seed_demo_school.py` | The demo school: 3 classes, 75 students, 6 weeks of history replayed through the engine |
| `provision_demo.py` | Activates the item bank (`--bank-only`); with no option, creates a small test tenant |
| `login.py` | `POST /demo/login` — shared-password login, wired in by the API if this folder is present |
| `deploy/` | The demo Docker stack (one subdomain, no Keycloak) |

Locally: `make demo-reset` from the repository root. The rest of this document covers putting it
online.

Minimal stack for school meetings: Caddy (automatic TLS) → Next.js + FastAPI →
Postgres. **No Keycloak and no Keycloak database** — the demo logs in with a shared password, real
SSO being out of scope.

```
Caddy :443  ─┬─ /api/*  → backend:8000   (prefix stripped)
             └─ /*      → frontend:3000
                          app-db (Postgres)
```

## The landing page is not touched

`atlaslearning.ae` and `www.` are served by Netlify and stay that way. You add **only one
A record** for `demo.`, and Caddy only requests a certificate for that
subdomain — hence no `includeSubDomains` on HSTS: from a subdomain,
that directive would commit the whole domain, Netlify included.

## 1. DNS (at the domain registrar)

Only one record to add:

| Type | Name   | Value              | TTL |
|------|--------|--------------------|-----|
| A    | `demo` | `<VM IP>`          | 3600 |

Don't touch any other line. Check propagation before deploying:

```bash
dig +short demo.atlaslearning.ae      # should return the VM's IP
```

> Caddy requests its certificate on first boot. If DNS doesn't point here yet, the
> request fails **and consumes the Let's Encrypt quota** (5 failures per hour per domain).
> `deploy.sh` therefore refuses to start on inconsistent DNS — let it do its job.

## 2. The VM — Oracle Cloud, UAE region

`deploy/infra/oci/` provisions everything (VM + network + deployment) on Oracle's Always Free tier
in the UAE region. Free forever, and **the data stays in the Gulf** — which is worth saying
in meetings.

To do once, and only by you (identity):

1. **Create the OCI account.** ⚠ The *home region* is **irreversible**: choose
   `me-abudhabi-1` (UAE Central) or `me-dubai-1`. Always Free only exists in the home
   region — get it wrong and you lose the free tier in the UAE.
2. **Generate an API key**: Console → Profile → *User settings* → *API Keys* → *Add API
   Key*. The configuration block shown gives `tenancy_ocid`, `user_ocid` and
   `fingerprint`; the private key is downloaded at that point.

Then:

```bash
cd deploy/infra/oci
cp terraform.tfvars.example terraform.tfvars   # fill in the OCIDs, deploy_profile="demo"
terraform init && terraform apply
terraform output next_steps                    # the IP and the exact DNS record
```

> **ARM capacity.** The `VM.Standard.A1.Flex` shape is sometimes saturated in the UAE
> ("out of capacity"). It is the only real hazard of the free tier: try again later, or
> target another *availability domain*. Nothing to fix in the configuration.

### Or any other VM

Docker and open ports 80/443 are enough. Plan for **2 vCPU / 4 GB** (the stack
reserves ~2.5 GB).

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && exec su -l $USER
```

## 3. Deployment

```bash
git clone <repo> && cd atlas-learning/demo/deploy
DEMO_DOMAIN=demo.atlaslearning.ae ./deploy.sh
```

The script generates the missing secrets, including a password **you can type during a video call**
(e.g. `Atlas-hK7mqRt2xv` — no O/0 or l/1), builds the images and brings up the stack. The initial
seed — curriculum framework, 300 items, Arabic version, demo school, 6 weeks of history —
runs on first boot in ~40 s, **without any network call**.

```bash
docker compose logs -f backend     # follow the seeding
```

## 4. Between two meetings

```bash
cd demo/deploy && ./reset.sh
```

Rebuilds the school — students, responses, measurements, diagnoses — in ~35 s. The curriculum framework and
the item bank are not touched: they are invariants, and a meeting doesn't dirty
them.

## 5. The accounts

Same password for all, displayed by `deploy.sh` and kept in `.env` on the VM
(never under version control). The first five cover the journey you pitch; the next three exist
so that no product screen is unreachable if the question comes up (review
2026-09-20: parent, IT admin and linguist were not seeded, and their magic links
went nowhere without SMTP).

| Account | What it opens |
|---|---|
| `director@alnoor.demo` | School view — step 1 of the journey |
| `teacher.c@alnoor.demo` | Grade 4 — C, the class that is falling behind |
| `teacher.a@alnoor.demo` | Grade 4 — A, the contrast |
| `teacher.b@alnoor.demo` | Grade 4 — B |
| `student049@alnoor.demo` | Live session — step 5 |
| `parent@alnoor.demo` | Trajectory of the showcase student, read-only (no session possible) |
| `it.admin@alnoor.demo` | IT console: checklist, directory, sync, audit, export |
| `linguist@alnoor.demo` | Arabic validation queue (Atlas staff back office) |

The session lasts 4 h (`AUTH_SESSION_TTL_S`): a meeting doesn't end with a
logout in the middle of a screen share. Ten wrong passwords in ten minutes block
the IP and the email for ten minutes (429) — the password is shared, not public.

## What this stack is not

It is **not** meant for real student data. `ATLAS_ENV=demo` enables
shared-password login; `ATLAS_ENV=prod` disables it (the endpoint returns
404), and the production image doesn't ship this folder: the route doesn't exist there. For a real pilot, `deploy/prod/` is what you need to deploy: Keycloak SSO, TOTP,
retention, audit.
