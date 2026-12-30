# A bookmarks API inside Lambda's always-free tier

This repo is a small bookmarks API on an AWS Lambda function URL, with Amazon DynamoDB for storage. It's built to cost $0 a month within the always-free allowances, and to have a known worst-case bill if traffic goes wrong.

It's written in AWS CDK (TypeScript). The tests run the real bundle against DynamoDB Local, and `npm run free-tier-model` works out how many requests a month stay free from measured duration and memory.

## Architecture

![Signed client calls a Lambda function URL, capped by reserved concurrency, which writes to DynamoDB](docs/architecture.png)

## What it does

Callers sign every request with AWS Signature Version 4 (SigV4). Lambda checks the signature before the function runs, then passes the caller's IAM identity to the handler. Each caller sees only their own bookmarks.

| Route | What happens |
|---|---|
| `POST /bookmarks` | Creates a bookmark from `{ url, title?, tags? }`. Returns 201 and `ETag: "1"` |
| `GET /bookmarks?limit=20&after=<id>` | Lists your bookmarks, newest first. `next` is the cursor for the next page |
| `GET /bookmarks/<id>` | Reads one bookmark, with its version in the `ETag` header |
| `PUT /bookmarks/<id>` | Replaces it. Needs `If-Match: "<version>"`. A stale version gets 412 |
| `DELETE /bookmarks/<id>` | Deletes it. `If-Match` is optional. A missing bookmark gets 404 |

Every write is a DynamoDB conditional write. A create never overwrites, an update never brings back a deleted bookmark, and two clients editing the same version can't both win.

## What keeps it at $0

| Piece | Setting | Why |
|---|---|---|
| Front door | Lambda function URL, `AWS_IAM` auth | No extra charge for the URL itself. Strangers get 403 |
| Function | Node.js 24, arm64, 256 MB, 5 s timeout | A request bills a few milliseconds. The 1M free requests run out long before the 400,000 free GB-seconds |
| Cost ceiling | Reserved concurrency 2 | At most 2 copies run at once, and the URL accepts at most 20 requests a second. Worst month: $23.04 |
| Alarms | Requests per day, GB-seconds per day, throttles | 3 of the 10 free alarm metrics, none of them metric math |
| Table | Provisioned, 5 read and 5 write units, no auto scaling | The always-free DynamoDB capacity is for provisioned tables only |
| Logs | JSON, 1-week retention, system log level WARN | A successful request writes no log bytes |

[docs/cost.md](docs/cost.md) shows the math and the sources. Treat $0 as a
bounded estimate, not a guarantee: it holds only while this API's share of the
account-wide always-free allowances lasts, and the reserved-concurrency
ceiling above is the modelled worst case if traffic goes wrong.

## When not to use this

- You need a public, anonymous, or browser-facing API: every request here is
  SigV4-signed by an IAM identity.
- You need throughput above the reserved-concurrency cap: the same cap that
  bounds the bill also throttles bursts (callers see 429s).
- Other workloads already consume the account's always-free allowances:
  the allowances are shared, so this API can bill even at low traffic.
  Alarms notify; they do not stop traffic or spending.

## Deploy

You need Node.js 24, AWS credentials, and a CDK-bootstrapped account.

```bash
npm ci
npm run check                                     # type check, lint, tests, synth with cdk-nag
npm run deploy -- -c alertEmail=you@example.com
```

The stack prints `Url`. Confirm the email subscription so the alarms reach you. Then run the smoke test with the same credentials. It finds the stack the way `cdk deploy` picks a Region: `AWS_REGION` first, then your profile's region, then us-east-1.

```bash
npm run smoke
```

It checks that an unsigned request gets 403, runs create, read, update and delete with signed requests, and sends a burst of 60 calls to confirm the reserved concurrency cap returns 429.

To let another IAM role call the API, deploy with `-c invokerArn=arn:aws:iam::<account>:role/<name>`. CDK grants it both permissions a function URL needs.

### Settings

| Context value | Default | What it changes |
|---|---|---|
| `reservedConcurrency` | 2 | The cap on parallel copies, and so on the bill |
| `memorySize` | 256 | Memory in MB. The compute alarm adjusts to it |
| `monthlyRequestBudget` | 1000000 | This API's share of the account's free requests |
| `monthlyGbSecondBudget` | 400000 | This API's share of the free GB-seconds |
| `reportLines` | false | `true` logs Lambda's START and REPORT lines, for measuring |

New AWS accounts start with a lower Lambda concurrency quota, and Lambda keeps 100 units unreserved. If the deploy fails on reserved concurrency, the steps to check and raise your quota are in [docs/runbook.md](docs/runbook.md), under the deploy section.

## Measure, then model

```bash
docker run -d --rm -p 8012:8000 amazon/dynamodb-local:3.3.2
AWS_ENDPOINT_URL_DYNAMODB=http://localhost:8012 npm run measure
npm run free-tier-model
```

`measure` runs the bundled handler 1,000 rounds against DynamoDB Local, one request at a time like a Lambda environment. It records the mean billed duration (each request rounded up to the next millisecond), peak memory, log bytes and response sizes in `measurements.json`.

`free-tier-model` turns those numbers into free requests a month, the bill past the free tier, and the worst case under reserved concurrency. Laptop numbers are a floor. After a deploy, pass real ones:

```bash
npm run free-tier-model -- --duration-ms 18 --memory-mb 256
```

## Tests

| Command | What runs | Needs |
|---|---|---|
| `npm test` | Unit tests, model tests, CDK template tests, cdk-nag, bundle checks | Nothing |
| `npm run test:int` | The real bundle against DynamoDB Local, including races | Docker |
| `npm run smoke` | Checks against your deployed stack | A deploy |

The integration tests send 20 updates of the same version at once and expect one winner and 19 refusals. They also check that 10 parallel deletes give one 204, that an update never brings back a deleted bookmark, and that one caller can't touch another's data. Each safeguard was broken on purpose once to confirm a test fails.

## More docs

- [docs/cost.md](docs/cost.md): the free-tier math and the cost ceiling
- [docs/security.md](docs/security.md): auth, isolation between callers, and what we left out
- [docs/runbook.md](docs/runbook.md): what to do when an alarm fires

## Clean up

```bash
npm run destroy
```

The stack keeps the bookmarks table on purpose. Delete it in the DynamoDB console when you're sure.

## The $0 / always-free series

This repo is one of six InfraTales repos about staying inside AWS always-free
allowances. "$0" here means $0 only while usage stays within those allowances;
allowances are account-wide, so other workloads in the same account count too.

- [lambda-always-free-api](https://github.com/InfraTales/lambda-always-free-api) — an API inside Lambda's always-free tier
- [aws-zero-spend-guardrails](https://github.com/InfraTales/aws-zero-spend-guardrails) — budgets, alerts and a spend freeze for a new account
- [dynamodb-always-free-design](https://github.com/InfraTales/dynamodb-always-free-design) — DynamoDB design around the always-free capacity
- [cognito-free-auth](https://github.com/InfraTales/cognito-free-auth) — authentication within the free allowance
- [free-scheduled-workflows](https://github.com/InfraTales/free-scheduled-workflows) — scheduled workflows within free allowances
- [free-tier-observability](https://github.com/InfraTales/free-tier-observability) — observability within free allowances

Licensed MIT-0.

## About

Created by Rahul Ladumor / [InfraTales](https://github.com/InfraTales).
More production-AWS writing and reference architectures:
[rahulladumor.com](https://rahulladumor.com).

