# Payment Webhook Reconciler

[![webhook_ci](https://github.com/rma10000/payment-webhook-reconciler/actions/workflows/webhook_ci.yml/badge.svg)](https://github.com/rma10000/payment-webhook-reconciler/actions/workflows/webhook_ci.yml)

A local payment webhook simulator and SQL audit tool built with Python, FastAPI, and SQLite that checks event_id idempotency keys, tests retry backoffs, and catches dropped events (£0 runtime cost)

## Why I Built This 
Working in production support for high-volume payment platforms, two problems come up constantly during peak traffic: merchant webhook endpoints timing out under load, and retry queues sending the same event twice. Testing fixes safely without an external sandbox is hard, so I built this local tool to reproduce both issues on my own machine

*  Idempotency comes first: Repeat event IDs get ignored at the receiver so duplicate retry payloads never double-credit a payment
*  Controlled failure testing: The local receiver throws HTTP 500 errors roughly 25% of the time so retry backoffs can be tested under realistic load
*  SQL audit trail: Comparing the gateway ledger against received webhooks isolates missing GBP transactions so support teams can replay them quickly

## Before and After

* Before: Peak traffic causes merchant endpoints to drop webhooks or retry queues to send duplicates, leaving support engineers to dig through raw logs by hand to find missing GBP payments
* After: Duplicate events are ignored cleanly, transient HTTP 500 errors recover through backoff retries, and the audit script flags any undelivered transactions into a local report file in seconds

## System Design
![System Design](docs/paymentwebhooksystemdesign.svg)

## First Time Setup and Launch
Both the offline pytest suite and the local webhook simulator run completely locally with zero external API keys required (£0 runtime cost)

### Mac & Linux
```bash
git clone https://github.com/rma10000/payment-webhook-reconciler.git
cd payment-webhook-reconciler

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt

# Run the unit tests
python -m pytest -v

# Start the simulator (hit Ctrl+C once it finishes), then run the SQL audit
python gateway_simulator.py
python reconcile.py
```

### Windows PowerShell

```powershell
git clone https://github.com/rma10000/payment-webhook-reconciler.git
cd payment-webhook-reconciler
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -v
python gateway_simulator.py
python reconcile.py
```


### Alternative Quick Run (Windows PowerShell)

If you want to install dependencies, run the test suite, and launch the simulator in a single command without a virtual environment:

```PowerShell
python -m pip install -r requirements.txt; python -m pytest -v; python gateway_simulator.py
```

Once `"Simulation complete..."` appears, press **Ctrl + C** and run `python reconcile.py` to generate the audit report

## Rerunning Later

### Mac & Linux 

```bash
source .venv/bin/activate  
python gateway_simulator.py 
python reconcile.py
```

### Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1 
python gateway_simulator.py
python reconcile.py
```


## How It Works

Simulated payment events move through a four-step local pipeline backed by FastAPI and SQLite to catch duplicate deliveries and dropped webhooks

* Step 1 (Mock Traffic and Errors): Seeds a local database, starts a FastAPI endpoint that fails roughly 25% of requests with HTTP 500s, and sends 20 captured payments plus occasional duplicates
* Step 2 (Idempotency Check): Inspects each incoming event key and skips duplicates before saving state
* Step 3 (Backoff Retries): Retries failed requests up to three times with growing wait times
* Step 4 (SQL Audit): Compares the ledger table against the receiver table using a left join and writes any missing transactions to a text report



## Test Results
Verified via pytest (test_reconcile.py) against local SQLite, covering duplicate event_id rejection and missing webhook detection

```text
[OK] Delivered tx_1c4f01b1 on attempt 1

Simulation complete. Press Ctrl+C to stop server, then run `python reconcile.py`

=== Payment Reconciliation Report ===
Missing Merchant Webhooks Found: 0

Report saved to reconciliation_report.txt
Task complete
```

*(If a transaction fails all three delivery attempts, the script logs the missing `tx_id` and amount in GBP so it can be replayed.)*


## Engineering Trade-offs
Key design choices made to keep local testing simple while reflecting real payment platform constraints

* **SQLite for portability:** I used SQLite so anyone cloning this repo can run it straight away with zero setup. In a real multi-worker environment, this would sit on PostgreSQL using `INSERT ... ON CONFLICT DO NOTHING` to handle concurrency properly.
* **Dead-letter queue:** Next thing I want to add is routing webhooks that fail all 3 retries into a separate `dlq_events` table with a replay script


## Project Structure 

```diff
@@ payment-webhook-reconciler/ @@
  ├── .gitignore                                # SQLite Databases and generated report files excludes virtual environments
  ├──  docs/                                    # System Design
  ├──  gateway_simulator.py                     # Seeds a payments.db, runs the FASTAPI /webhook receiver and simulates 20 payments with retries
  ├──  reconcile.py                             # Runs a SQL LEFT JOIN between gateway_ledger and merchant_webhooks to flag dropped events
  ├──  test_reconcile.py                        # Pytest Suite verifying duplicate event_id rejection and missing webhook detection
  ├──  requirements.txt                         # Python Dependencies 
  ├──  README.MD                                # Project Overview 
```  
