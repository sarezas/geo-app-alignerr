# geo-app

A Lithuanian land parcel information service. Enter any address or click the map to get a full site report: cadastral data, soil composition, protected area overlaps, construction permits, broadband coverage, nearby amenities, flood risk, geology, and groundwater conditions.

Reports are gated behind a credit paywall (1 credit = 1 full report). Paysera Checkout handles payments. B2B API access is available for brokers, notaries, and developers.

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, react-leaflet, i18next (LT/EN), Amplify v6 |
| Backend | Node.js, Express, PostgreSQL + PostGIS, `aws-jwt-verify` |
| Auth | AWS Cognito (email/password) |
| Payments | Paysera Checkout (Classic) |
| Spatial data | 2.6 M Lithuanian cadastral parcels + 1.1 M address points, imported monthly from RC open-data GDB files |
| Infrastructure | AWS (ECS Fargate, RDS PostgreSQL, CloudFront + S3, Cognito, shared ALB) |
| IaC | Terraform — bootstrap + prod environment |
| CI/CD | GitHub Actions with OIDC (no long-lived AWS keys) |

## Repository layout

```
apps/web/              React frontend
services/api/          Express backend
services/importer/     One-shot ETL: RC GDB → PostGIS (parcels + address spatial join)
infra/
  bootstrap/           One-time: S3 state, DynamoDB locks, OIDC role, dev Cognito
  modules/
    alb/               Shared Application Load Balancer (one ALB, path-based routing)
    cdn/               CloudFront distribution + S3 bucket
    cognito/           Cognito user pool + app client
    ecr/               ECR repositories
    ecs-service/       Generic ECS Fargate service (routes via shared ALB)
    network/           VPC, public/private subnets, internet gateway
    rds/               RDS PostgreSQL instance
  envs/
    prod/              Production stack (VPC, RDS, ECR, ECS, Cognito, CloudFront)
      terraform.tfvars Non-sensitive config — committed to git
.github/workflows/
  ci.yml               Typecheck + build on every PR and push to main
  terraform.yml        Plan on PR (posted as comment), apply on merge to main
  deploy.yml           Triggered by CI passing on main — deploys app to AWS
rc-data-dump/          Local: downloaded RC GDB files (gitignored)
```

---

## Development environment

In development the frontend and backend run **locally**, the database runs in **Docker**, and auth goes through a real **AWS Cognito** user pool created during bootstrap.

### Prerequisites

- Node.js 22+, pnpm 9+, Docker Desktop
- Terraform 1.5+
- AWS CLI (`aws configure`) with an IAM user that can create Cognito, IAM, S3, and DynamoDB resources

### Step 1 — Bootstrap *(once per AWS account)*

Bootstrap is the only Terraform you ever run manually. It creates everything needed for local development and for CI/CD in one apply:

| Resource | Purpose |
|----------|---------|
| S3 bucket | Remote Terraform state for prod |
| DynamoDB table | Terraform state locking |
| GitHub Actions IAM role | OIDC trust — CI authenticates without long-lived keys |
| Dev Cognito user pool | Real auth for local development |

```bash
cd infra/bootstrap
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars:
#   state_bucket_name = "geo-app-terraform-state-YOURACCOUNTID-ENV"  # globally unique
#   lock_table_name   = "geo-app-tf-locks-ENV"
#   github_repo       = "yourusername/geo-app"

terraform init
terraform apply
```

Copy the outputs you'll need:

```bash
terraform output dev_cognito_user_pool_id        # → COGNITO_USER_POOL_ID in .env
terraform output dev_cognito_user_pool_client_id  # → COGNITO_CLIENT_ID in .env
terraform output github_actions_role_arn          # → AWS_DEPLOY_ROLE_ARN GitHub secret
```

### Step 2 — Start local PostgreSQL

```bash
docker compose up postgres -d
```

Starts `postgis/postgis:16-3.5` on `localhost:5432`, database `geoapp`, user `postgres`, password `postgres`. The PostGIS image is required — the plain `postgres:16` image is missing the extension files.

> **Upgrading from `postgres:16`?** The pgdata volume format is identical. Force-recreate the container with the new image — data is preserved:
> ```bash
> docker compose up -d --force-recreate postgres
> ```

### Step 3 — Configure environment variables

```bash
cp .env.example .env
```

Fill in `.env`:

```env
# API
API_PORT=4000
DATABASE_URL=postgres://postgres:postgres@localhost:5432/geoapp
CORS_ORIGINS=http://localhost:5173
FRONTEND_URL=http://localhost:5173

# Cognito — from terraform output in infra/bootstrap/
COGNITO_USER_POOL_ID=eu-north-1_XXXXXXXXX
COGNITO_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxx

# Paysera Checkout — from https://developers.paysera.com (project settings)
# Leave blank to run without payments (auth still works)
PAYSERA_PROJECT_ID=xxxxx
PAYSERA_SIGN_PASSWORD=xxxxx
PAYSERA_TEST_MODE=true
API_URL=http://localhost:4000

# Web (Vite)
VITE_API_BASE_URL=http://localhost:4000
VITE_COGNITO_USER_POOL_ID=eu-north-1_XXXXXXXXX
VITE_COGNITO_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Step 4 — Install dependencies and start services

```bash
pnpm install

# In separate terminals:
pnpm --filter @geoapp/api dev    # API on http://localhost:4000
pnpm --filter @geoapp/web dev    # Frontend on http://localhost:5173
```

```bash
curl http://localhost:4000/api/v1/health
# → {"ok":true,"db":"reachable"}
```

### Testing Paysera locally

Paysera doesn't have a webhook-forwarding CLI like Stripe's — the callback URL is sent inline with each checkout request, so it just needs to be publicly reachable. Use a tunnel:

```bash
ngrok http 4000
# Set in .env: API_URL=https://xxxxxxxxxxxx.ngrok-free.app
```

With `PAYSERA_TEST_MODE=true`, checkout opens Paysera's sandbox payment page. Complete a test payment and confirm the callback hit `POST /api/v1/payments/callback` in your API logs.

---

## Spatial data (RC import)

The map and address lookups depend on a local PostGIS copy of two Registrų Centras (RC) open-data datasets. They are **not** fetched at runtime — they are bulk-imported once and refreshed monthly. The import is handled by `services/importer/`, a Docker image containing GDAL + psql.

### What gets imported

| Dataset | Layer | Rows | Key fields |
|---------|-------|------|------------|
| Cadastral parcels | `parcels_public` | ~2.6 M | `kadastro_nr`, `unikalus_nr`, `pask_tipas`, `skl_plotas`, `sav_pavadinimas`, `seniunijos_pavad`, geometry (MultiPolygon) |
| Address register | `adresai` | ~1.1 M | `adresas` (full address string), `NR` (house number), `GAT_PAV` (street), `GYV_PAV` (locality), geometry (Point) |

After the raw import, a `ST_Within` spatial join matches each address point to the parcel polygon that contains it. This gives each parcel an accurate street address including subdivided-plot suffixes (e.g. "Kranto g. 4" vs "Kranto g. 4a").

Both source datasets are in **EPSG:3346** (LKS94 Lithuania TM). The importer reprojects to **EPSG:4326** for PostGIS storage.

---

### Downloading source data

Source: [geoportal.lt RC open-data catalogue](https://www.geoportal.lt/geoportal/vi-registru-centras-#savedSearchId={6F74C19F-4347-40A7-B53B-A6735F7761F2}&collapsed=true)

Download both datasets as ZIP archives (ESRI FileGDB format):

| Dataset | File inside ZIP |
|---------|----------------|
| **Kadastrinių žemės sklypų geografinių duomenų bazė** | `RC_atviri_sklypai.gdb/` |
| **Adresų registro geografinių duomenų bazė** | `RC_atviri_adresai.gdb/` |

Both are updated monthly by RC. Revision dates are shown in the catalogue.

---

### Local import (first time or monthly refresh)

```bash
# 1. Download both datasets from the geoportal link above.
#    Chrome saves them as "Unconfirmed XXXXXX.crdownload" — these ARE valid ZIP archives
#    despite the extension. Move them to rc-data-dump/ and extract directly:

mkdir -p rc-data-dump/extracted/sklypai rc-data-dump/extracted/adresai

# Replace the filenames below with whatever Chrome assigned (check ~/Downloads):
unzip "rc-data-dump/Unconfirmed XXXXXX.crdownload" -d rc-data-dump/extracted/sklypai
unzip "rc-data-dump/Unconfirmed YYYYYY.crdownload" -d rc-data-dump/extracted/adresai

# To identify which file is which, look at the size:
#   ~724 MB → parcels (sklypai)
#   ~982 MB → addresses (adresai)
# Or check the GDB name inside: unzip -l "Unconfirmed XXXXXX.crdownload" | head -3

# Expected result after extraction:
#   rc-data-dump/extracted/sklypai/RC_atviri_sklypai.gdb/
#   rc-data-dump/extracted/adresai/RC_atviri_adresai.gdb/

# 2. Make sure Postgres is running with PostGIS (see Step 2 in Development environment):
docker compose up postgres -d

# 3. Run the importer (30–60 min — bulk COPY + spatial join):
docker compose --profile import run --rm importer
```

The importer logs timing at each stage. When done it prints a row count summary:

```
total_parcels | with_address
--------------+--------------
      2615392 |      1127290
```

The `parcels` table is swapped atomically at the end — the API tile endpoint never sees an empty table.

---

### Production S3 upload + ECS trigger

The production importer reads the GDB ZIPs from the S3 bucket created by Terraform (`geo-app-prod-rc-data`). Upload new files before triggering the task.

```bash
# Rename the .crdownload files Chrome saved before uploading
# (check file sizes to identify which is which: ~724 MB = parcels, ~982 MB = addresses)
mv "rc-data-dump/Unconfirmed XXXXXX.crdownload" rc-data-dump/RC_atviri_sklypai.zip
mv "rc-data-dump/Unconfirmed YYYYYY.crdownload" rc-data-dump/RC_atviri_adresai.zip

# Upload to S3
aws s3 cp rc-data-dump/RC_atviri_sklypai.zip \
  s3://geo-app-prod-rc-data/rc-data/RC_atviri_sklypai.zip

aws s3 cp rc-data-dump/RC_atviri_adresai.zip \
  s3://geo-app-prod-rc-data/rc-data/RC_atviri_adresai.zip
```

S3 versioning is enabled — previous ZIPs are retained for 90 days in case a rollback is needed.

Then trigger the ECS Fargate task manually (replace `<CLUSTER>`, `<SUBNETS>`, `<IMPORTER_SG_ID>` with values from `terraform output` / the AWS Console):

```bash
aws ecs run-task \
  --cluster <CLUSTER> \
  --task-definition geo-app-prod-importer \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={
    subnets=[<PUBLIC_SUBNET_1>,<PUBLIC_SUBNET_2>],
    securityGroups=[<IMPORTER_SG_ID>],
    assignPublicIp=ENABLED
  }"
```

Must be **public** subnets, not private — this VPC has no NAT gateway, so a private-subnet task has no route to the internet and fails pulling its `DATABASE_URL` secret from SSM (`ResourceInitializationError: unable to retrieve secrets from ssm ... context deadline exceeded`). The monthly EventBridge Scheduler trigger below uses public subnets for the same reason.

Monitor progress in CloudWatch Logs → log group `/ecs/geo-app-prod-importer`.

**Automatic monthly refresh**: EventBridge Scheduler triggers the task on the **1st of each month at 02:00 UTC** — no manual step needed once the new files are in S3.

---

### Building and pushing the importer image

The importer image is built separately from the API image and pushed to its own ECR repository.

```bash
# Build
docker build -t importer services/importer/

# Tag and push (replace <ACCOUNT_ID> and region as needed)
aws ecr get-login-password --region eu-north-1 | \
  docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com

docker tag importer \
  <ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com/geo-app-prod-importer:latest

docker push \
  <ACCOUNT_ID>.dkr.ecr.eu-north-1.amazonaws.com/geo-app-prod-importer:latest
```

The ECR repository URI is available via `terraform output importer_ecr_repository_uri`.

---

## Production environment

All resources run in AWS. The three CI/CD pipelines manage everything — no manual AWS commands after the initial setup.

### Prerequisites

- Bootstrap already applied (Step 1 above)
- Paysera production credentials (project ID + sign password, from your Paysera merchant account)
- A registered GitHub repository

### Step 1 — Add GitHub Actions secrets

In **Settings → Secrets and variables → Actions**, add these repository secrets:

| Secret | Value |
|--------|-------|
| `AWS_DEPLOY_ROLE_ARN` | from `terraform output github_actions_role_arn` in bootstrap |
| `TF_VAR_DB_PASSWORD` | strong production database password |
| `TF_VAR_PAYSERA_PROJECT_ID` | Paysera project ID |
| `TF_VAR_PAYSERA_SIGN_PASSWORD` | Paysera project sign password |

Paysera doesn't need a separate webhook-registration step the way Stripe did — the callback URL is sent inline with each checkout request (`services/api/src/routes/payments.ts`), so there's nothing to configure in a dashboard.

`paysera_test_mode` (in `infra/envs/prod/variables.tf`) **defaults to `true`**, so a first deploy runs Paysera in sandbox mode and never charges a real card even with live-looking credentials configured. Set `paysera_test_mode = false` in `terraform.tfvars` and re-apply once you're ready to accept real payments.

### Step 2 — First prod Terraform apply *(once)*

```bash
cd infra/envs/prod

# Edit backend.tf — fill in the S3 bucket and DynamoDB table names from bootstrap output.
# Commit backend.tf.

# Edit terraform.tfvars — set your frontend S3 bucket name (must be globally unique):
#   frontend_bucket_name = "geo-app-prod-web-YOURACCOUNTID"
# Commit terraform.tfvars.

terraform init
terraform apply
```

After apply, note the `cloudfront_domain` output. Uncomment the Cognito callback URLs in `terraform.tfvars`, set the domain, commit, and push — the pipeline will apply the update automatically:

```hcl
# infra/envs/prod/terraform.tfvars
cognito_callback_urls = ["https://xxxxxxxxxxxx.cloudfront.net/callback"]
cognito_logout_urls   = ["https://xxxxxxxxxxxx.cloudfront.net"]
```

### Custom domain (optional)

By default prod runs entirely on AWS-generated names: the frontend is served from the CloudFront default domain (`*.cloudfront.net`), and CloudFront talks to the API's ALB over **plain HTTP** (that hop never leaves AWS's network, but it does mean the `Authorization` bearer token travels unencrypted between CloudFront and the ALB). Setting `domain_name` in `terraform.tfvars` closes that gap and puts the app on a real domain — Terraform then:

- creates a **Route53 hosted zone** for the domain,
- requests and **DNS-validates two ACM certificates** automatically (one for the ALB, one for CloudFront — they can't share a cert; see why in the table below),
- gives the ALB an **HTTPS listener** and flips CloudFront's `/api/*` origin from `http-only` to `https-only`,
- points the domain's apex, `www`, and `api` subdomains at the right AWS resources,
- switches `FRONTEND_URL` / `API_URL` / `CORS_ORIGINS` on the API from the CloudFront default domain to the real one.

None of this touches anything outside AWS except one thing Terraform *can't* do for you: your registrar (Hostinger) has to be told Route53 is now in charge of this domain's DNS. That's why the rollout is split into two applies instead of one — the certificate validation step would otherwise sit there polling DNS that hasn't been pointed anywhere yet, and eventually time out.

| Step | Command / action | Why |
|---|---|---|
| 1. Set the domain | In `terraform.tfvars`: `domain_name = "sklypoataskaita.lt"` | This is the one switch that turns all of the above on. Everything stays exactly as it is today until this is set. |
| 2. Create just the DNS zone | `cd infra/envs/prod && terraform apply -target=aws_route53_zone.this` | A full apply at this point would also try to validate the ACM certificates — which needs Route53 to already be the domain's authority. Targeting just the zone creates it (fast) without triggering that wait. |
| 3. Delegate the domain | Copy the `route53_name_servers` output (4 values) and set them as this domain's nameservers in the Hostinger control panel | This is the actual handover: it tells the rest of the internet "ask AWS Route53, not Hostinger, how to resolve this domain." ACM's DNS validation only succeeds once this is visible publicly. |
| 4. Wait for propagation | No action — usually well under an hour, occasionally longer | DNS changes aren't instant; ACM will keep retrying validation on its own once the new nameservers are visible. |
| 5. Full apply | `terraform apply` (no `-target`) | With Route53 now authoritative, both ACM certificates validate quickly. This same apply adds the ALB's HTTPS listener and switches CloudFront over to the custom domain + `https-only`. |
| 6. Point Cognito at the real domain | Update `cognito_callback_urls` / `cognito_logout_urls` in `terraform.tfvars` to the real domain (same idea as the CloudFront-domain note above, just with the real domain instead), commit, push | Cognito only redirects back to URLs it's explicitly told about — it needs to know the login/logout redirect now happens on the real domain, not the CloudFront one. |

Terraform can be re-run safely at any point in this sequence — steps 2 and 5 are just `terraform apply` with different scope, not separate one-off scripts.

### Step 3 — Deploy

Push any change to `main`. The pipelines will run:

- **CI** — typecheck, build, Docker smoke-test
- **Terraform** (if `infra/**` changed) — applies infrastructure changes
- **Deploy** (when CI passes) — builds and pushes API image, builds frontend with Cognito IDs from SSM, rolling ECS deployment, S3 sync, CloudFront invalidation

---

## GitOps

### How the three pipelines fit together

| Pipeline | Trigger | What it does |
|----------|---------|-------------|
| `ci.yml` | every PR + push to `main` | Typecheck, build, Docker smoke-test |
| `terraform.yml` | `infra/**` changed on PR or push to `main` | Plan on PR → posted as PR comment; apply on merge |
| `deploy.yml` | CI passes on `main` | Build + push API image; build frontend (Cognito IDs read from SSM); rolling ECS deploy; S3 sync; CloudFront invalidation |

Terraform and Deploy are independent. An infra-only commit triggers Terraform but not Deploy. A code-only commit triggers CI → Deploy but not Terraform. A commit that changes both triggers all three concurrently.

All pipelines authenticate via OIDC — no long-lived AWS credentials anywhere.

### Making infrastructure changes

Edit any file under `infra/envs/prod/`, open a PR, and the Terraform pipeline posts the plan as a comment. Merge to `main` and it applies automatically.

`terraform.tfvars` is committed to git. Non-sensitive values (bucket name, Cognito callback URLs) live there. Sensitive values (passwords, API keys) are GitHub secrets passed as `TF_VAR_*` — never in the file.

### Shutting down production

Comment out all modules and resources in [infra/envs/prod/main.tf](infra/envs/prod/main.tf), commit, push to `main`. Terraform sees an empty configuration and destroys everything.

```hcl
/* infra/envs/prod/main.tf — uncomment to restore, leave commented to destroy */

# module "network"       { ... }
# module "ecr"           { ... }
# module "rds"           { ... }
# module "cognito"       { ... }
# module "shared_alb"  { ... }
# resource "aws_ssm_parameter" "..." { ... }
# module "api_service" { ... }
# module "cdn"         { ... }
```

The S3 bucket empties itself (`force_destroy = true`) and ECR purges its images (`force_delete = true`) before Terraform removes them. CloudFront takes ~15 minutes to disable before deletion. The bootstrap is unaffected.

### Shutting down development

```bash
docker compose down      # stop postgres (add -v to also delete the data volume)
```

To destroy the dev Cognito user pool (this permanently deletes all user accounts):

```bash
cd infra/bootstrap
terraform destroy -target=module.cognito_dev
```

### Complete teardown

1. Comment out prod resources and push to `main` (pipeline destroys prod)
2. Empty the Terraform state S3 bucket via the AWS Console (**S3 → your bucket → Empty** — required because versioning leaves delete markers that block bucket deletion)
3. Destroy bootstrap:

```bash
cd infra/bootstrap
terraform destroy
```

---

## Infrastructure

### Dev vs prod

| | Development | Production |
|---|---|---|
| Cognito | AWS (bootstrap) | AWS (prod env) |
| Database | Local Docker PostgreSQL | AWS RDS PostgreSQL |
| API | Local process (`pnpm dev`) | AWS ECS Fargate |
| Frontend | Local Vite dev server | AWS CloudFront + S3 |
| App secrets | Local `.env` file | AWS SSM Parameter Store |
| OIDC role | Bootstrap (shared) | Bootstrap (shared) |

### Network (prod)

- ECS tasks run in **public subnets** with public IPs — outbound API calls work without a NAT gateway (NAT gateways cost ~$32/month each)
- RDS is in **private subnets**, reachable only from the ECS security group
- A **single shared ALB** fronts all backend services; path-based listener rules route traffic to each service's target group (currently only `/api/*`)
- CloudFront routes `/api/*` to the shared ALB; everything else goes to S3
- The ALB's security group only accepts traffic from CloudFront's own IP ranges — it's not reachable directly from the internet
- CloudFront talks to the ALB over plain HTTP by default, or HTTPS once a custom domain is configured (see [Custom domain](#custom-domain-optional) above)

---

## API reference

Most endpoints are rate-limited to 60 req / 15 min per IP. Tile requests (`/tiles/*`) have a separate limit of 500 req / min. Coordinates must be within Lithuania (53–57 °N, 20–27 °E).

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/api/v1/health` | — | Health check + DB connectivity |
| `GET` | `/api/v1/me` | ✓ | User profile + credit balance |
| `GET` | `/api/v1/payments/packages` | — | Available credit packages |
| `POST` | `/api/v1/payments/checkout` | ✓ | Create Paysera Checkout redirect |
| `POST` | `/api/v1/payments/callback` | Paysera sig | Paysera payment notification receiver |
| `GET` | `/api/v1/soil/profile?lat=&lon=` | — | Soil composition by depth |
| `GET` | `/api/v1/geo/reverse?lat=&lon=` | — | Reverse geocode |
| `GET` | `/api/v1/geo/context?lat=&lon=` | — | Elevation, geology, water, flood risk |
| `GET` | `/api/v1/geo/amenities?lat=&lon=` | — | Nearest schools, hospitals, banks (10 km) |
| `GET` | `/api/v1/geo/broadband?lat=&lon=` | — | Mobile and fixed broadband coverage |
| `GET` | `/api/v1/parcel/info?lat=&lon=` | — | Cadastral parcel, protected areas, permits |
| `GET` | `/api/v1/parcel/shapes?minLat=&maxLat=&minLon=&maxLon=` | — | Parcel polygons for a map viewport bbox (hover layer) |
| `GET` | `/api/v1/tiles/:z/:x/:y.mvt` | — | Mapbox Vector Tiles from PostGIS (zoom ≥ 13, 500 req/min limit) |

Routes marked ✓ require `Authorization: Bearer <cognito_access_token>`.

### Parcel data flow

| Endpoint | Primary source | Fallback | Enrichment |
|----------|---------------|----------|------------|
| `/parcel/info` | PostGIS `ST_Contains` point query (~10–30 ms) | RC ArcGIS open-data API | OSP, infostatyba, Vilnius ArcGIS (always external) |
| `/parcel/shapes` | PostGIS bbox query with GiST index (~20–80 ms) | — (returns empty if table not imported) | — |
| `/tiles/:z/:x/:y.mvt` | PostGIS `ST_AsMVT` + `ST_TileEnvelope` | 204 No Content if table empty | — |

`/parcel/info` results are cached for 7 days; `/parcel/shapes` for 30 days (matches the monthly RC import cycle). The government INSPIRE WFS and RC ArcGIS services are no longer called for interactive map operations — only for enrichment data that is not in the local database (OSP protected areas, building permits, Vilnius-specific ownership data).

## Database

Migrations run automatically on API startup (`services/api/src/db/migrate.ts`). Tables:

| Table | Purpose | Populated by |
|-------|---------|-------------|
| `parcels` | 2.6 M cadastral parcel polygons + resolved addresses | `services/importer` (monthly) |
| `app_cache` | External API response cache (key/value + TTL) | API at runtime |
| `users` | Accounts keyed by Cognito `sub` UUID | API on first login |
| `credits` | Immutable credit ledger — each row is a delta event | API on purchase/report |
| `payments` | Paysera payment records | API on callback |
| `api_keys` | B2B API key management | API |
| `usage_log` | Append-only audit log of all gated API calls | API at runtime |

Credit balance: `SELECT SUM(delta) FROM credits WHERE user_id = $1` — no denormalised column that can drift.

The `parcels` table is created empty by the migration and populated by the importer. The tile endpoint (`GET /api/v1/tiles/{z}/{x}/{y}.mvt`) returns 204 until the first import completes.
