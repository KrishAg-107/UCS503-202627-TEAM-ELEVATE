# Elevate Test Platform: User Guide

**Title:** Elevate Test Platform
**Guide for:** Developers and testers who want to check an API or website, and administrators who run the platform
**Purpose of this guide:** Explain what the platform does, how to run a test, and how to read the results

---

## Contents

1. [Introduction](#1-introduction)
2. [Before you begin](#2-before-you-begin)
3. [Key concepts](#3-key-concepts)
4. [Opening the application](#4-opening-the-application)
5. [Running a test](#5-running-a-test)
6. [Unlocking more checks](#6-unlocking-more-checks)
7. [Configuring modules (advanced)](#7-configuring-modules-advanced)
8. [Understanding your results](#8-understanding-your-results)
9. [Printable reports](#9-printable-reports)
10. [Using the Load Tester tab](#10-using-the-load-tester-tab)
11. [Using the REST API](#11-using-the-rest-api)
12. [Safety and limits](#12-safety-and-limits)
13. [Troubleshooting and FAQ](#13-troubleshooting-and-faq)

---

## 1. Introduction

### 1.1 What the platform does

The Elevate Test Platform is a testing service for APIs and websites. Instead of asking you to configure separate tools, it asks you to choose from five goals, and the platform:

1. selects the test modules that match your goals,
2. explains any test it cannot run and why,
3. runs the eligible tests safely,
4. gives you one overall verdict with detailed findings and fix hints.

### 1.2 Who it is for

| If you are a... | You can use it to... |
| --- | --- |
| **Developer** | Find common API and website issues earlier and prioritize fixes from the report |
| **Tester** | Prepare repeatable scenarios and review several types of checks in one place |
| **Project team** | Run checks before a release or after a change to support regression testing and quality reviews |

### 1.3 What it can check

| Quality goal | In plain words |
| --- | --- |
| Reliability | Does the service handle bad input and failures without crashing? |
| Security basics | Does it avoid leaking internal details and accept hostile input safely? |
| Abuse protection | Does it limit excessive or abusive traffic? |
| API correctness | Does it behave the way its API description says? |
| Performance | Does it stay fast and stable under load? |

### 1.4 What it does not do

- It is **not a complete security audit.** The security checks are early indicators of common problems.
- It is **not a substitute for statistically rigorous benchmarking.** A single load run shows how one configuration behaved once.
- It **tests only what you point it at.** Checks that need extra inputs are skipped until you provide them.

---

## 2. Before you begin

You will need:

| Item | Required? | Notes |
| --- | --- | --- |
| The platform's web address | Yes | Provided by your administrator |
| An API key | Yes| Entered in the key box at the top of the application |
| The URL of the target to test | Yes | The API or website you want to check |
| Permission to test the target | **Yes** | Some test require you to be the owner |
| An OpenAPI JSON URL | Optional | Unlocks the API contract checks |
| A bearer token for the target | Optional | Unlocks authentication checks; never stored |

---

## 3. Key concepts

### 3.1 Quality criteria

The five goals you pick from: `reliability`, `security-basics`, `abuse-protection`, `api-correctness`, and `performance`.

### 3.2 Test modules

A **module** is a group of related checks. Four modules are available:

| Module | Serves these goals | Needs | Sends heavy traffic? |
| --- | --- | --- | --- |
| `error_handling` | reliability, security-basics, api-correctness | Target URL | No |
| `api_contract` | api-correctness | Target URL and OpenAPI URL | No |
| `rate_limiting` | abuse-protection, security-basics | Target URL and verified ownership | **Yes** |
| `load` | performance, reliability | Target URL and verified ownership | **Yes** (slow) |

You never need to pick modules yourself. You pick goals, and the platform picks modules.

### 3.3 The plan

The **plan** is the list of modules that will run and the modules that will be skipped, each with a reason. Previewing the plan is a **dry run**: it sends no traffic to your target.

### 3.4 Check statuses

Every individual check ends with one of five statuses:

| Status | Meaning |
| --- | --- |
| **PASS** | The check succeeded |
| **WARN** | Something is questionable but not clearly wrong |
| **FAIL** | The check found a problem |
| **ERROR** | The check itself crashed or timed out |
| **SKIPPED** | A requirement was missing; the reason is shown |

### 3.5 The overall verdict

The overall verdict is the **worst status** among all checks. The order, from worst to best, is: ERROR, FAIL, WARN, PASS, SKIPPED.

### 3.6 Ownership verification

To protect other people's systems, the heavy-traffic modules run only after you **prove you own the target**. You do this by publishing a token issued by the platform on your target.

---

## 4. Opening the application

1. Open the platform's web address in your browser.
2. If your administrator has set an API key, enter it in the API-key box at the top of the page.
3. Choose a tab:

| Tab | Use it for |
| --- | --- |
| **Test Platform** | The criteria-driven test selection |
| **Load Tester** | Solely for Load testing |

If something goes wrong in a page component, the application shows an error message instead of a blank page.

---

## 5. Running a test

This section walks through a complete run in the **Test Platform** tab.

### Step 1: Enter the target

In the **1. Target** panel, fill in:

| Field | Required? | Purpose |
| --- | --- | --- |
| Target URL | Yes | The API or website to test |
| OpenAPI JSON URL | Optional | Enables contract tests |
| Bearer token | Optional | Enables authentication checks; never stored |

### Step 2: Choose what to test

In **2. What do you want to test?**, tick the goals you care about:

- **reliability**: handles bad input and failures without crashing
- **security-basics**: does not leak internals or accept hostile input
- **abuse-protection**: limits excessive or abusive traffic
- **api-correctness**: behaves the way its API description says
- **performance**: stays fast and stable under load

For most first runs, the defaults and the optional fields are enough. To fine-tune individual modules, open **Advanced: options per module (JSON)** (see [section 7](#7-configuring-modules-advanced)).

### Step 3: Preview the plan

Click **Preview plan**. The **3. Plan** panel appears and lists every module:

- **PASS** next to a module means it is eligible and will run, together with the goals it covers.
- **SKIPPED** next to a module means it cannot run yet. The reason is shown beside it.

Example: for a target with no OpenAPI URL and no ownership verification, you might see:

```
PASS     error_handling  - covers api-correctness, reliability
SKIPPED  api_contract    - missing input: openapi
SKIPPED  load            - ownership of the target is not verified
SKIPPED  rate_limiting   - ownership of the target is not verified
```

Nothing has been sent to your target at this point.

### Step 4: Run the tests

Click **Run tests**. The run starts immediately and continues in the background. The page keeps checking the run status for you, so you can leave it open and wait.

### Step 5: Read the results

When the run completes, the overall verdict and the findings of each module appear.

---

## 6. Unlocking more checks

### 6.1 Provide an OpenAPI description

Contract checks (`api_contract`) compare your live service with its published API description.

1. Find the URL of your OpenAPI JSON document.
2. Enter it in the **OpenAPI JSON URL** field.
3. Choose **api-correctness** in step 2.
4. Click **Preview plan**. `api_contract` should now be eligible.

### 6.2 Verify ownership of your target

Rate-limit and load checks need proof that you control the target.

1. In the plan area, find the message **Prove you own this target to unlock the load and rate-limit tests.**
2. Click **Get verification token**.
3. Publish the token on your target at this path:
   ```
   /.well-known/testkit-verify
   ```
4. Ask the platform to verify the token.
5. Click **Preview plan** again. `rate_limiting` and `load` should now be eligible.

Administrators of a controlled environment can instead list trusted hosts on the server, in which case no token is needed for those hosts.

---

## 7. Configuring modules (advanced)

For finer control, open **Advanced: options per module (JSON)** and enter settings for the modules you want to tune. Any module you do not mention uses its defaults.

### 7.1 Example

```json
{
  "error_handling": {
    "endpoints": [
      { "method": "POST", "path": "/items", "body": { "name": "widget" } }
    ]
  },
  "rate_limiting": {
    "endpoint": { "method": "GET", "path": "/limited" },
    "max_wait_s": 0
  },
  "load": {
    "users": 5,
    "spawn_rate": 5,
    "duration_seconds": 10,
    "path": "/unlimited"
  }
}
```

### 7.2 Options by module

| Module | Option | What it does |
| --- | --- | --- |
| `error_handling` | `endpoints` | Endpoints to probe. Each has a `method`, a `path`, and optionally a `body`. **Without endpoints, body-based checks are skipped.** |
| `rate_limiting` | `endpoint` | The endpoint to send the capped burst to |
| `rate_limiting` | `max_wait_s` | How long to wait when checking recovery after the rate-limit window |
| `load` | `users`, `spawn_rate`, `duration_seconds`, `path` | Size, ramp-up speed, length, and target path of the load test |
| `load` | thresholds | Warn/fail thresholds can be overridden |
| `api_contract` | `allow_write_calls` | Allows `POST`, `PUT` and `PATCH` calls. Off by default |

### 7.3 Built-in safeguards

- `error_handling` **never sends `DELETE` or `PATCH`.**
- `api_contract` calls only `GET` by default and **never calls `DELETE`.**
- Rate-limit bursts are capped: default 100 requests, hard ceiling 300.
- Load tests are capped: at most 1000 users, a spawn rate of at most 20 per second, and a duration of at most 300 seconds.

---

## 8. Understanding your results

### 8.1 The verdict banner

At the top of the results, the verdict banner shows the overall verdict and a count of checks by status. Example:

```
Overall verdict: WARN    10 skipped · 1 warn · 4 pass
```

### 8.2 Module results

Under the banner, each module that ran has its own section showing:

- the module name and its worst status,
- how long it took,
- how many requests it sent and how many endpoints it probed (for example, `0.1s · requests: 6, endpoints: 1`),
- one row per check, with a status badge, a check ID such as `T9.7`, a title, and a one-line explanation.

Rows with extra evidence have a **details** link that opens the raw evidence.

### 8.3 Worked example

A real evaluation run against an AWS API Gateway endpoint, with no OpenAPI URL and no ownership verification, produced:

| Check | Status | What it means |
| --- | --- | --- |
| T9.7 Unknown routes answer 404 and unknown methods 405 | **WARN** | An unsupported method on `/` returned 404 instead of 405 |
| T9.8 Injection-style input is handled safely | PASS | No server error and no unescaped reflection |
| T9.9 Error responses do not leak internals | PASS | 6 error responses checked; nothing sensitive in them |
| T9.10 Errors share one shape | PASS | All 6 error responses use one format |
| T9.12 Error responses are fast | PASS | All 6 error responses took under 2 seconds |

The overall verdict was **WARN**: **4 pass, 1 warn, 10 skipped**. The 10 skipped checks belonged to `api_contract`, `rate_limiting`, and `load`, because no OpenAPI URL and no ownership verification were supplied.

### 8.4 What to do with each status

| Status | Recommended action |
| --- | --- |
| **FAIL** | Treat as a real problem. Read the fix hint and evidence, correct it, and rerun |
| **WARN** | Review it. It may be a genuine weakness or an acceptable choice |
| **ERROR** | The check could not complete. Look at the details, then rerun. A crash or timeout in one check does not stop the others |
| **SKIPPED** | Not a failure. It tells you what coverage you would gain by providing the missing input |
| **PASS** | No action needed |

### 8.5 Fix hints

Where possible, a finding includes a **How to fix** hint. For example, the T9.7 warning above says to return 404 for unknown paths and 405 for unsupported methods, because a catch-all that answers 200 hides mistakes.

### 8.6 Rerunning after a fix

Use the findings to guide debugging, fix the issue, and run the same configuration again. Compare the new verdict with the old one to confirm the problem is resolved.

---

## 9. Printable reports

Every completed run has a self-contained HTML report that you can open in a browser, print, or save as PDF. It contains each finding with its status, explanation, evidence and fix hint. All content in the report is escaped, so it is safe to open and share.

The report address has this form:

```
<platform address>/api/v2/runs/<run id>/report.html
```

If the server requires an API key, access to the report follows the same rules as other API calls.

---

## 10. Using the Load Tester tab

The **Load Tester** tab is the original tool from which the platform grew. Use it when you want to focus on load testing alone.

With it you can:

1. **Analyze a target:** the tool checks reachability and classifies the target.
2. **Generate edge cases or crawl pages:** for an API, paste a sample JSON body and the tool generates edge cases; for a website, it can discover pages to test.
3. **Choose what to run:** select individual cases rather than running the entire generated set.
4. **Configure the load:** set the number of users, the spawn rate, and the duration.
5. **Run asynchronously:** the test runs in the background using Locust, and you can watch its status.
6. **Review results:** see requests, failures, and average, minimum and maximum response times per case, with totals.
7. **Compare runs:** pick two completed runs and compare total requests, failures, average response time, requests per second, and duration.

Large load tests (more than 50 users) are split into child jobs. Their results are merged automatically.

> Load testing requires ownership verification of the target, just like the `load` module in the Test Platform tab.

---

## 11. Using the REST API

Developers and CI systems can use the platform without the web interface.

### 11.1 Authentication

If the server has an API key set, send this header on every call except `/api/health`:

```
X-API-Key: <your key>
```

### 11.2 Endpoints

| Method and path | Purpose |
| --- | --- |
| `GET /api/health` | Check that the service is alive (open to everyone) |
| `GET /api/v2/criteria` | List the quality goals |
| `GET /api/v2/modules` | List the modules |
| `POST /api/v2/plan` | Dry run: modules selected and skipped, with reasons. Sends no traffic |
| `POST /api/v2/runs` | Start a run |
| `GET /api/v2/runs` | List runs |
| `GET /api/v2/runs/{id}` | Run status and findings |
| `GET /api/v2/runs/{id}/report.html` | Printable report |
| `POST /api/v2/ownership/token` | Issue an ownership token |
| `POST /api/v2/ownership/verify` | Check an ownership token |

### 11.3 Starting a run

```bash
curl -X POST https://<platform>/api/v2/runs \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <your key>" \
  -d '{
    "url": "https://target.example.com",
    "criteria": ["reliability", "api-correctness"],
    "openapi_url": "https://target.example.com/openapi.json",
    "auth_token": "optional bearer token for the target",
    "options": {
      "error_handling": {
        "endpoints": [
          { "method": "POST", "path": "/items", "body": { "name": "widget" } }
        ]
      }
    }
  }'
```

A successful call returns `202` with a run ID and the selected and skipped modules:

```json
{ "run_id": "...", "selected": [ ... ], "skipped": [ ... ] }
```

### 11.4 Getting the results

Poll `GET /api/v2/runs/{id}` until `status` is `done` or `failed`. Then read:

- `verdict`: the overall verdict,
- `results[].findings[]`: each finding, with `check_id`, `title`, `status`, `detail`, `evidence`, and `fix_hint`.

### 11.5 Error responses

| Code | Meaning |
| --- | --- |
| `400` | The request failed validation; the message says why |
| `401` | Missing or wrong API key |
| `404` | Unknown run |
| `429` | Too many active runs (at most 3 at a time) |

---

## 12. Safety and limits

The platform sends real traffic to the address you give it, so it has several protections.

| Protection | What it means for you |
| --- | --- |
| **SSRF guard** | The platform refuses loopback, private, link-local and cloud-metadata addresses and unusual URL schemes. This also applies to redirects |
| **Allowed hosts** | The administrator can restrict the platform to a list of hosts. Anything else is refused |
| **Ownership proof** | Heavy-traffic modules run only for targets you have verified |
| **API key** | If set, every API call except `/api/health` needs the key |
| **Request budgets** | Each module has a cap on requests and on running time |
| **Isolation** | Each module runs separately with a timeout. A crash or hang becomes an ERROR result instead of stopping the run |
| **Secrets** | Your bearer token is used in memory only, scrubbed from results, and never stored or returned |
| **Run limits** | At most 3 active runs at a time. Unfinished runs left by a stopped server are marked `failed` after 30 minutes |

Known limits of the platform: DNS rebinding is not fully pinned, and the platform uses one shared API key rather than per-user accounts.

---

## 13. Troubleshooting and FAQ

### Troubleshooting

| Problem | What to do |
| --- | --- |
| The plan shows `missing input: openapi` | Enter the OpenAPI JSON URL and preview the plan again |
| The plan shows `ownership of the target is not verified` | Complete ownership verification ([section 6.2](#62-verify-ownership-of-your-target)) |
| Some error-handling checks are skipped | Add `endpoints` under `error_handling` in the advanced options |
| The platform refuses my target | The address may be private, loopback, or not on the allowed-hosts list. Ask your administrator |
| I get `401` | Enter the correct API key |
| I get `429` when starting a run | Three runs are already active. Wait for one to finish and try again |
| I get `400` | Read the message; it explains what to correct. Check that the options text is 20 KB or smaller |
| The page seems stuck | The page retries status checks and reports the real error. Check the message and try reloading |
| A run stays "running" for a long time | If a server stopped mid-run, the run is marked `failed` after 30 minutes. Start a new run |

### FAQ

**Why were so many checks skipped?**
Skipped checks mean a requirement is missing, such as an OpenAPI URL or ownership verification. Each skip tells you which. Providing the input unlocks the checks.

**Is a WARN verdict bad?**
Not necessarily. WARN means something deserves review. Read the finding and its fix hint, then decide.

**Does Preview plan send requests to my site?**
No. The plan is a dry run.

**Is my bearer token stored?**
No. It is kept in memory during the run and scrubbed from stored results.

**Can the platform modify or delete my data?**
By default it does not. `error_handling` never sends `DELETE` or `PATCH`, and `api_contract` uses `GET` only unless you enable write calls. It never calls `DELETE`.

**Can I use it to test someone else's website?**
No. Heavy-traffic checks require proof of ownership, and you should only test targets you are authorized to test.

**Does a PASS verdict mean my service is secure?**
No. The checks are early indicators of common problems, not a complete security audit.

---