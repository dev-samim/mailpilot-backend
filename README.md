# 🚀 MailPilot

**MailPilot** is a plan-based bulk email platform built to demonstrate **production-grade backend engineering** using **Node.js, Redis, and BullMQ**.

It focuses on **asynchronous processing, scalability, reliability, and clean architecture** — the same patterns used in real-world SaaS systems like Mailchimp or Brevo.

---

## ✨ Key Features

* 🔐 **Authentication & Plans**

  * JWT-based authentication
  * Free vs Pro plans
  * Plan-based email limits

* 📬 **Bulk Email Campaigns**

  * Create bulk email campaigns
  * Upload recipients (CSV / list)
  * Schedule campaigns for future delivery

* ⚙️ **Background Processing (BullMQ)**

  * Asynchronous email delivery
  * Automatic retries with exponential backoff
  * Delayed and scheduled jobs

* 🚦 **Plan-Based Priority Queues**

  * Free users → low priority queue
  * Pro users → high priority queue
  * Different worker concurrency per plan

* 🧯 **Failure Handling**

  * Dead Letter Queue (DLQ)
  * Failed job inspection & retry

* 📊 **Observability**

  * Bull Board dashboard
  * Job status monitoring

---

## 🧠 Why MailPilot?

Sending emails synchronously blocks APIs and leads to unreliable systems. MailPilot demonstrates how to:

* Keep APIs fast and non-blocking
* Handle large email bursts safely
* Recover automatically from crashes
* Scale background workers independently

---

## 🏗️ Architecture Overview

```
Client
  ↓
API Server (Express)
  ↓
Redis (BullMQ Queues)
  ↓
Email Workers
  ↓
Email Provider (SMTP / SES)
```

---

## 📁 Project Structure

```
mailpilot/
│
├── api/
│   ├── routes/           # Auth, campaigns, emails
│   ├── controllers/      # Business logic
│   ├── queues/           # Queue producers
│   └── server.ts
│
├── worker/
│   ├── email.worker.ts   # Email processors
│   └── processors/
│
├── shared/
│   └── redis.ts          # Shared Redis connection
│
├── docker-compose.yml
└── README.md
```

---

## 🔑 Core Concepts Used

* **BullMQ**: Queues, Workers, Retries, Backoff, Delays
* **Redis**: Job persistence, rate limiting, idempotency
* **Separation of Concerns**: API vs Worker services
* **Fault Tolerance**: Crash recovery, retries, DLQ

---

## 🔌 API Endpoints (Sample)

### Auth

```http
POST /auth/register
POST /auth/login
```

### Campaigns

```http
POST /campaigns
POST /campaigns/:id/schedule
GET  /campaigns/:id/status
```

### Emails

```http
POST /emails/send
```

---

## 🚦 Plan-Based Queue Strategy

| Plan | Queue      | Priority | Rate Limit     |
| ---- | ---------- | -------- | -------------- |
| Free | email-free | Low      | 20 emails/min  |
| Pro  | email-pro  | High     | 500 emails/min |

Each queue is processed by **dedicated workers** with different concurrency levels.

---

## 🔁 Retry & Failure Strategy

* Each email job retries automatically
* Exponential backoff between retries
* Failed jobs moved to DLQ
* Manual retry supported via dashboard

---

## 📊 Dashboard (Bull Board)

MailPilot integrates **Bull Board** for queue monitoring:

* View active / completed / failed jobs
* Retry failed emails
* Inspect error reasons

---

## 📌 Resume Highlight

> Built **MailPilot**, a scalable bulk email platform using Node.js, Redis, and BullMQ with plan-based priority queues, retries, rate limiting, delayed scheduling, and fault-tolerant background workers.

---

## 🚀 Future Enhancements

* Email open & click tracking
* Webhooks for delivery events
* SMS & push notifications
* Auto-scaling workers
* Multi-tenant organizations

