# ⚡ Serverless To-Do

A to-do app built the serverless way: a **Go Lambda** behind **API Gateway (HTTP API)**, tasks stored in **DynamoDB**, and all of the AWS infrastructure described in **Terraform**. The frontend is a **Next.js** app.

> **Status: work in progress.** The Lambda's CRUD logic and the DynamoDB table are written. The API routes, the frontend and a working first `terraform apply` are still missing. See the [roadmap](#-roadmap).

## Architecture

```mermaid
flowchart LR
    ui[Next.js frontend] -->|HTTPS| api[API Gateway<br/>HTTP API]
    api -->|proxy integration| fn[Lambda · Go<br/>todo handler]
    fn -->|PutItem / Query / DeleteItem| ddb[(DynamoDB<br/>to-dos<br/>GSI: DateIndex)]
    tf[Terraform] -. provisions .-> api & fn & ddb
```

## API

A single Lambda routes by HTTP method:

| Method | Route | What it does |
|---|---|---|
| `POST` | `/todos` | Create a task `{ "id", "task", "date" }` |
| `GET` | `/todos/{date}` | List the tasks for a day, using the `DateIndex` GSI |
| `PUT` | `/todos/{id}` | Replace a task |
| `DELETE` | `/todos/{id}` | Delete a task |

## Repository layout

```
lambda/      Go handler (aws-lambda-go + aws-sdk-go)
terraform/   API Gateway, Lambda, DynamoDB and IAM
frontend/    Next.js 15 + Tailwind (starter for now)
```

## Running it

```bash
# 1. Build the Lambda for the provided.al2023 runtime
cd lambda
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -tags lambda.norpc -o bootstrap main.go
zip ../terraform/lambda.zip bootstrap

# 2. Provision
cd ../terraform
terraform init
terraform apply

# 3. Frontend
cd ../frontend
npm install
npm run dev
```

## 🗺️ Roadmap

**Fixes needed before the first deploy**
- [ ] `iam.tf`: `jsondecode` → `jsonencode`; principal `lambda.amazonaws,com` → `lambda.amazonaws.com`; policy name `AmazonDyunamoDBFullAccess` is misspelled
- [ ] `api_gateway.tf`: stage name `$dafault` → `$default`; add `aws_apigatewayv2_integration`, the four `aws_apigatewayv2_route`s and an `aws_lambda_permission` for API Gateway
- [ ] `lambda.tf`: `go1.x` is deprecated; move to `provided.al2023` with `handler = "bootstrap"` and `architectures = ["arm64"]`
- [ ] `main.tf`: add the `terraform {}` block and `provider "aws"`; fill in `outputs.tf` with the API URL
- [ ] Table name: the code uses `todos` and Terraform creates `to-dos`. Pass it as an env var (`TABLE_NAME`)
- [ ] The table key is `id` + `date`, so `DeleteItem` must also send `date` (or make `id` the only key)

**Improvements**
- [ ] Least-privilege IAM: replace `AmazonDynamoDBFullAccess` with a policy for this table only
- [ ] Generate `id` on the server (UUID) and validate the body; return JSON errors
- [ ] Migrate to `aws-sdk-go-v2`; read the region from the Lambda environment
- [ ] CORS on the HTTP API, then build the real frontend (list by day, add, complete, delete)
- [ ] GitHub Actions: `go test`, `terraform fmt/validate/plan` on PRs, apply on merge via OIDC
- [ ] Remote state in S3, with native S3 state locking
