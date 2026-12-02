# cua-replay

**Let a model figure out a task once. Then run it forever without the model.**

Browser agents are slow, cost money on every run, and can do something different each time. That's a bad fit for work like recording payments in an old ERP. Here, an LLM agent works through the task once in a sandbox. The run is compiled into a small typed program that a person reviews and signs off on. Every run after that replays the program in a real browser with no model at all.

The target is [Dolibarr](https://www.dolibarr.org/), a real open-source ERP running in Docker. I didn't write its markup, it has no test IDs, and its REST API serves as an independent check on what actually happened.

```mermaid
flowchart LR
    G([Goal]) --> D[Discovery<br/>LLM drives the browser]
    D -- trace --> C[Compiler]
    C -- draft --> R{Review<br/>second person signs the hash}
    R -- approved --> X[Replay<br/>no model]
    X --> O([Typed result])
    X <-. stuck or CAPTCHA .-> H[Human takes over<br/>the same browser]
```

## One model run becomes a replayable program

The model took 5 turns to find a customer's outstanding balance. The compiler turned them into 4 replay steps: it kept 3 actions, added an identity check the model never did, and dropped the attempt that failed.

![Discovery to capability: each model turn and the replay step it compiled into](docs/views/view-discovery-lineage.png)

The result is [one JSON file](capabilities/dolibarr/lookup_customer_outstanding@1.0.0.json): typed inputs and outputs, the expected screen before each step, and ranked ways to find each element. Each locator has to match exactly one element, or the step fails.

## Payments happen once, or a person decides

Clicking "Validate" on a payment can't be undone. So before the click, a ledger records the attempt. If the response never comes back, the run doesn't guess and doesn't retry. It ends as `COMMIT_UNKNOWN` and hands the verdict to a person.

![Replay timeline of a payment whose response was lost, ending in COMMIT_UNKNOWN](docs/views/view-commit-unknown.png)

I tested this by cutting the network at the worst moments. Dolibarr's own API showed exactly one payment every time.

## A person can take over the live browser

When replay hits something only a human can handle, like a login CAPTCHA, it pauses and an operator claims the same browser window from a small web console. Automation is locked out until they hand it back.

![Replay timeline: the CAPTCHA hands the session to a person, who solves it and hands it back](docs/views/view-captcha-handoff.png)

## Results

| | |
|---|---|
| Lookup task, 11 test cases run 3 times each | 33 of 33 passed, no flaky runs ([suite](evidence/validation_suite.json)) |
| Payment task, 5 cases including a lost response | 5 of 5 passed ([run](evidence/validations/val-m6-gate.json)) |
| Automated tests | 850+ |
| Model calls per replay | 0 |

## Guardrails

- The model never sees real inputs or credentials, only placeholder tokens.
- Every action goes through one policy check, deny by default, with a network allowlist.
- Secrets and personal data are redacted from every log.
- A capability only runs once a second person approves its exact hash. Edit the file and the approval goes stale.

## Try it

```bash
uv sync && uv run playwright install chromium && cp .env.example .env
uv run cua demo up                     # Dolibarr in Docker, seeded (about 3 min the first time)
uv run cua replay dolibarr.lookup_customer_outstanding --input customer_code=CU2601-00902 --headed
```

No API key is needed to replay. Setup on Windows, running discovery yourself, payments and the test suites are all in [docs/usage.md](docs/usage.md).

## Where to look

| | |
|---|---|
| [REPORT.md](REPORT.md) | Design decisions and what I rejected, the artifact schema, every failure case |
| [evidence/](evidence/README.md) | Recorded runs: discovery, replay, lost response, policy denial, CAPTCHA handoff |
| [docs/views/](docs/views/) | Each run rendered as an HTML timeline (download and open `index.html`) |
| [docs/architecture.svg](docs/architecture.svg) | Full architecture diagram |

Python, Playwright, FastAPI, Pydantic, SQLite, Docker. The discovery model in the recorded runs is Claude, but the model sits behind one adapter and can be swapped. I built this with Claude Code as my development tool.
