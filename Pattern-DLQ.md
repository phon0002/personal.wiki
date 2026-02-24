# Pattern: Dead Letter Queue (DLQ)

## 🏷️ Category
**Architecture → Reliability → Messaging**

## 🎯 Intent
Isolate and safely handle messages that cannot be processed successfully after multiple attempts, without impacting the throughput or stability of the primary message flow.

## 📖 Problem
In asynchronous and event-driven systems:
- Some messages may consistently fail processing
- Infinite retries can:
  - Block queues
  - Increase cost
  - Mask systemic failures
- Failing messages need to be preserved for investigation

A mechanism is needed to **prevent poison messages from disrupting the system**.

## 🧩 Applicability
Use this pattern when:
- Processing messages asynchronously
- Retrying failed messages automatically
- Failures may be transient or permanent
- Message loss is unacceptable
- Operational visibility is required

## 💡 Solution
Introduce a **Dead Letter Queue (DLQ)**:
- Messages are retried a finite number of times
- After exceeding retry limits, messages are moved to a DLQ
- DLQ acts as a quarantine for failed messages

## 🏗️ Structure
