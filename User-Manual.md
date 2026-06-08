# User Manual

## X402 Payment-Based WebAssembly Job Workflow Scheduler for Browsers.

This document is the **end-user guide for website workers** — people
who want to connect a wallet, run compute jobs in a browser tab, and receive
accepted-job reward records that can be settled as USDC.                                                  

---

## 1. What You Need to Run as a Worker

- A modern Chromium-based browser (Chrome, Edge, or Brave). Opera and Firefox also work.
- A Coinbase Wallet browser extension (or another EIP-1193 wallet such as
  MetaMask). Workers don't need any starting balance.

---

## 2. Getting started

Users access the system by opening the application URL in a Chromium-based
web browser (Chrome, Edge, or Brave). When the page loads, the top bar
shows three navigation buttons (**Worker**, **Payments**, **Live
Workflow**) and a **Connect Wallet** button.

---

## 3. Connecting a Wallet

The application uses a wallet signature instead of an email/password
login.

1. Click the **Connect Wallet** button at the top of the page.
2. If multiple wallet extensions are installed, a dialog appears —
   choose one.
3. The wallet asks for permission to share an account. Pick the
   account where accepted-job rewards should be sent.
4. The page requests a signature. The wallet shows a popup asking you
   to sign a short text message. Click **Sign**. *This does not move
   any funds — it only proves you own the address.*
5. If the signature succeeds, the wallet badge reads
   **wallet: verified 0x…** and a 12-hour session is stored in the
   browser.

If a signature fails, the badge reads **wallet: verification failed** —
make sure the wallet is unlocked, then click **Connect Wallet** again.

---

## 4. Main Features

### 4.1 Worker Page Description

The top of the Worker page shows two badges:

| Status badge | Meaning                                                              |
| ------------ | -------------------------------------------------------------------- |
| `idle`       | Loop not running, or running but no jobs available right now          |
| `working`    | Pulling, running, or submitting a job                                |
| `error`      | The last action failed — check the **Logs** panel                     |

| Wallet badge                                  | Meaning                                                |
| --------------------------------------------- | ------------------------------------------------------ |
| `wallet: disconnected`                        | No wallet connected                                    |
| `wallet: signature requested 0x…`             | Waiting for you to approve the signature popup         |
| `wallet: verified 0x…`                        | Connected — you can click **Start**                    |
| `wallet: verification failed 0x…`             | Signature step failed — click **Connect Wallet** again |
| `wallet: account changed 0x…`                 | You switched accounts in the wallet — reconnect        |
| `wallet: session expired, reconnect required` | 12 h session ended — click **Connect Wallet** again    |

### 4.2 Start / Stop Working

After connecting a wallet, the **Worker Controls** panel becomes
active.

| Button           | Effect                                                          |
| ---------------- | --------------------------------------------------------------- |
| **Start**        | Begin pulling jobs from the scheduler and running them          |
| **Stop**         | Stop the loop.                                                  |
| **Fetch Stats**  | Print the scheduler's current job counters to the Logs panel.    |

While running, the **Current Assignment** panel shows the job's JSON
and the **Logs** panel scrolls every action (pull, execute, submit) in
real time.

### 4.3 Viewing Payments

Clicking the **Payments** button in the top bar opens the payment
history for your wallet. Every accepted job reward produces one row.

Payments page columns

| Column       | Shows                                                           |
| ------------ | -------------------------------------------------------------------------- |
| Updated      | Last time the payment record changed                                       |
| Status       | `pending_x402_transfer`, `processing_x402_transfer`, `confirmed`, `retry`, or `needs_reconciliation` |
| Amount       | USDC reward amount for that single accepted job                            |
| Workflow     | Workflow id that produced the reward                                       |
| Job          | Job id that produced the reward                                            |
| Tx           | Transaction hash once the transfer is confirmed, or `-` otherwise          |

### 4.4 Viewing the Live Workflow

Clicking **Live Workflow** opens a read-only view of the workflow that
the scheduler is currently running, including each step's status and
which workers are assigned to which jobs.
This view is mainly for demonstrations and debugging. It is useful to
workers, but it is closer to an operator view than a required worker action.

---

## 5. Error Messages

| Message                                          | Meaning                                              | User action                                                       |
| ------------------------------------------------ | ---------------------------------------------------- | ----------------------------------------------------------------- |
| `No wallet extension found`                      | The browser has no compatible wallet                 | Install Coinbase Wallet or MetaMask and refresh the page          |
| `wallet: verification failed`                    | The signature step failed                            | Unlock the wallet and click Connect again                         |
| `wallet: session expired, reconnect required`    | 12-hour session ended                                | Click **Connect Wallet** and sign again                           |
| `wasm worker timeout` (in Logs)                  | The job took longer than 45 seconds                  | Nothing — the scheduler reassigns the job automatically           |
| `worker error` (in Logs)                         | The WebAssembly program crashed                      | Click **Stop**, then **Start** again                              |
| Payment stuck on `pending_x402_transfer` / `processing_x402_transfer` | Transfer is waiting in queue or being processed       | Wait a few seconds and refresh the Payments page                  |
| Payment stuck on `needs_reconciliation`          | An interrupted transfer requires manual review       | Ask the operator (Should rarely happen)                                           |

## 6. Disconnecting

The application has no "Logout" button. To end your session:

- **Switch the account** in your wallet extension — the page detects
  this and clears the session.
- **Disconnect** the site from your wallet extension's connected-sites
  list.
- **Do nothing** — sessions expire automatically after 12 hours.

Closing the tab does *not* log you out. Reopening the URL within 12
hours restores the verified state without asking for another signature.

---
