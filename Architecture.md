# System Architecture

## Overview Flow

```plaintext
EventBridge → Lambda → DynamoDB → Gmail SMTP
```

---

## Component Breakdown

### 1. AWS EventBridge
- Triggers the Lambda function **daily at 3:00 PM (KST)**
- Acts as a scheduled job (cron-like)

### 2. AWS Lambda (Newsletter Sender)
- Upon trigger:
  - Reads all subscribed users from **DynamoDB**
  - For each user:
    - Checks their favorite teams
    - Fetches today's NBA games via **nba_api**
    - Generates an HTML newsletter using **Jinja2**
    - Sends the email using **Gmail SMTP**

> This entire process happens inside **one Lambda function**, using a loop.

### 3. Amazon DynamoDB
- Stores subscriber data: email, selected teams, timestamps, etc.
- The Lambda function queries this table to determine who to send emails to

### 4. Gmail SMTP
- Sends email via `smtplib` and `email.message.EmailMessage`
- Uses environment variables to store Gmail address and app password
- The email content is rendered using a Jinja2 HTML template

---

## Limitations of This Architecture

| Issue | Description |
|-------|-------------|
| Lambda timeout risk | As subscriber count increases, the Lambda may exceed its max execution time |
| Slow performance | Repeated SMTP connections in a loop slow down delivery |
| No retry handling | Failed email sends are not recoverable without manual intervention |
| Poor scalability | Sequential processing cannot handle large-scale loads efficiently |

---

## Advantages (For This Phase)

| Strength | Why it works |
|----------|--------------|
| Simple & Lightweight | Easy to build and test as a monolith Lambda |
| Quick MVP | Good for proof-of-concept and internal testing |
| Fully Serverless | No need to manage infrastructure or background jobs manually |

---

## What’s Next?

To improve scalability and reliability, the system will evolve into a more event-driven architecture using **SQS**:

```plaintext
EventBridge → Lambda (sends message to SQS) → SQS → Lambda (sends email)
```

Benefits:
- Decouples email sending from the main Lambda
- Enables **parallel processing** and retry logic
- Handles failure gracefully with **Dead Letter Queues (DLQ)**
