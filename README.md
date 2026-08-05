# Welcome to the aws-cdk-initial-setup - CDK TypeScript project

This is a blank project for CDK development with TypeScript.

The `cdk.json` file tells the CDK Toolkit how to execute your app.

## Environment Setup

Before deploying, you need to set up your environment variables:

1. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and replace `your-email@example.com` with your actual email address:

   ```bash
   ALERT_EMAIL_ADDRESS=youremail@domain.com
   ```

3. **Important**: The `.env` file is ignored by git and won't be committed to the repository.

## Selecting an AWS Account

The CDK CLI has no login of its own — it uses the standard AWS SDK credential
chain, so you authenticate the same way as for the AWS CLI. There are three
steps: **authenticate** (prove who you are), **select** which account to act on,
and **confirm** before deploying.

### 1. Authenticate

**Option A — IAM Identity Center / SSO (recommended):**

```bash
# One-time setup per profile
aws configure sso

# Log in (opens browser) — repeat when the session expires
aws sso login --profile my-profile
```

**Option B — Static access keys:**

```bash
aws configure --profile my-profile
# prompts for: Access Key ID, Secret Access Key, region, output format
```

### 2. Select which account/profile is active

A profile maps to a specific account + permission set. Pick it in one of three
ways (highest priority first):

| Method            | Command                              | Scope           |
| ----------------- | ------------------------------------ | --------------- |
| Per-command flag  | `npx cdk deploy --profile my-profile`| Single command  |
| Env var (session) | `export AWS_PROFILE=my-profile`      | Current shell   |
| Default profile   | `[default]` in `~/.aws/config`       | Fallback        |

### 3. Confirm before deploying

Always verify you're pointing at the intended account:

```bash
aws sts get-caller-identity --profile my-profile
```

This returns the `Account` ID and `Arn`. If it fails, you're not authenticated.

### First deploy to a new account/region

Before the first deploy to any account/region, bootstrap it once:

```bash
npx cdk bootstrap --profile my-profile
```

You can combine account selection with the required environment variable:

```bash
ALERT_EMAIL_ADDRESS=youremail@domain.com npx cdk deploy --profile my-profile
```

## Deployment

For deployment in different environments (CI/CD, production), set the environment variable directly:

```bash
# Local deployment
ALERT_EMAIL_ADDRESS=youremail@domain.com npx cdk deploy

# Or export it first
export ALERT_EMAIL_ADDRESS=youremail@domain.com
npx cdk deploy
```

## Deploying a Specific Stack

A single CDK app can contain one or more "stacks" (each stack is a group of AWS
resources that get created and deleted together). This project currently defines
one stack named **`AwsBudgetAlarmsStack`** (see [bin/aws-cdk-initial-setup.ts](bin/aws-cdk-initial-setup.ts)).

### 1. See which stacks exist

Run this to list every stack in the app by name:

```bash
npx cdk list
```

You'll see output like:

```text
AwsBudgetAlarmsStack
```

### 2. Deploy one stack by name

Pass the stack name (exactly as shown by `cdk list`) to the `deploy` command:

```bash
ALERT_EMAIL_ADDRESS=youremail@domain.com npx cdk deploy AwsBudgetAlarmsStack
```

> Tip: `npx cdk deploy` with no name works too when there's only one stack, but
> naming it explicitly is a good habit and is **required** once you have more
> than one stack. If you run `npx cdk deploy` with multiple stacks and no name,
> the CLI will refuse and ask you to pick one.

### 3. Other handy per-stack commands

Every command that acts on stacks accepts a stack name the same way:

```bash
# Preview the changes for just this stack before deploying
npx cdk diff AwsBudgetAlarmsStack

# See the generated CloudFormation template for just this stack
npx cdk synth AwsBudgetAlarmsStack

# Tear down (delete) just this stack
npx cdk destroy AwsBudgetAlarmsStack
```

### 4. Deploying several (or all) stacks at once

If you later add more stacks, you can target several by listing their names, or
use wildcards / `--all`:

```bash
# Deploy two named stacks
npx cdk deploy StackOne StackTwo

# Deploy every stack whose name starts with "Aws"
npx cdk deploy "Aws*"

# Deploy every stack in the app
npx cdk deploy --all
```

> First-time setup: if this is a brand-new AWS account/region, you may be asked
> to run `npx cdk bootstrap` once before your first deploy. Just follow the
> prompt if it appears.

## Useful commands

* `npm run build`   compile typescript to js
* `npm run watch`   watch for changes and compile
* `npm run test`    perform the jest unit tests
* `npx cdk deploy`  deploy this stack to your default AWS account/region
* `npx cdk diff`    compare deployed stack with current state
* `npx cdk synth`   emits the synthesized CloudFormation template
