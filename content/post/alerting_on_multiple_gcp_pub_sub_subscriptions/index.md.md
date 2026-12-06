---
title: "📡 Alerting on Multiple GCP Pub/Sub Subscriptions Without Losing Your Mind 🚨"
date: 2026-12-06
description: "How to consolidate Pub/Sub lag and DLQ alerts cleanly in Terraform."
categories: ["Observability", "GCP"]
tags: ["Terraform", "PubSub", "Alerting"]
image: "alert2.jpg"
---

## ✨ Introduction:

Alerting for event-driven services on Google Cloud quickly turns into copy-paste sprawl 📋. Every new Pub/Sub subscription can mean another Terraform block, another static threshold, and more tuning once production traffic hits 📉.

Recently, while setting up monitoring for subscriptions with very different traffic patterns—steady streams, spiky batch processors, and occasional config events—I hit a common issue: **one static threshold rarely fits every subscription, and dozens of separate policies get hard to maintain 🕸️.**

**Regex-based PromQL and threshold policies** solve this cleanly ✨—letting one policy monitor multiple subscriptions while tracking incidents per series.

## 🛠️ Why Static Queue Depth Alerts Fall Short

A common starting point is `pubsub.googleapis.com/subscription/num_undelivered_messages` with a fixed limit, like alerting above `2,000` unacked messages.

That breaks down across mixed workloads:

* 📈 **High-throughput or bursty queues** can cross a static count during normal batch runs and drain minutes later.

* 🪶 **Low-volume or critical queues** (like cache or config events) may see few messages, where even a small backlog matters.

* ⚠️ **Gauge alignment bugs** happen easily—for example, using `ALIGN_SUM` over a multi-minute window on a gauge metric sums snapshots and triggers false alerts.

### 🤖 Using `oldest_unacked_message_age` + Baseline + Floor

`pubsub.googleapis.com/subscription/oldest_unacked_message_age` measures **how long the oldest unacked message has waited** ⏱️, giving a better signal of consumer lag across different traffic volumes.

A **PromQL condition** in `google_monitoring_alert_policy` lets you match a group of subscriptions with one regex, such as `subscription_id=~".*-my_subscription-name(-subscriber)?-to-alloy"`.

Three guardrails keep noise down:

1️⃣ **Rolling Baseline (`2 * avg_over_time(...[6h])`):** Compares current lag to double the 6-hour average, giving active or variable queues headroom for normal swings.
2️⃣ **Minimum Floor (`> 300` seconds):** Stops tiny blips on fast queues from firing `CRITICAL` alerts.
3️⃣ **Sustained Duration (`180s`):** Requires the breach to hold for 3 minutes before opening an incident, ignoring brief spikes that drain right away.

```
resource "google_monitoring_alert_policy" "pubsub_my_workload_name_to_alloy_unacked_message_lag" {
  project      = var.service_prod_project_id
  display_name = "pubsub-unack-age-above-6h-avg-my-subscription-to-alloy"
  combiner     = "OR"
  severity     = "CRITICAL"

  user_labels = {
    "service"    = "pubsub"
    "workload"   = "my_workload"
    "managed_by" = "terraform"
  }

  alert_strategy {
    auto_close = "604800s"
    notification_prompts = [
      "OPENED",
      "CLOSED"
    ]
  }

  conditions {
    display_name = "My Subscription - Unacked age > 2x 6h avg and > 5m"
    condition_prometheus_query_language {
      duration = "180s"
      query    = <<-EOT
        pubsub_googleapis_com:subscription_oldest_unacked_message_age{subscription_id=~".*-my-subscription-name(-subscriber)?-to-alloy"}
        >
        (2 * avg_over_time(pubsub_googleapis_com:subscription_oldest_unacked_message_age{subscription_id=~".*-my-subscription-name(-subscriber)?-to-alloy"}[6h]))
        and
        pubsub_googleapis_com:subscription_oldest_unacked_message_age{subscription_id=~".*-my-subscription-name(-subscriber)?-to-alloy"} > 300
      EOT
    }
  }

  documentation {
    content   = <<-EOT
      This alert fires when the oldest unacknowledged message for subscription `$${metric.label.subscription_id}` (matching `*-my-subscription-name(-subscriber)?-to-alloy`) exceeds double its 6-hour average AND is older than 5 minutes for 3 consecutive minutes.
      DASHBOARD_LINK: <dashboard_link>
      EOT
    mime_type = var.alert_documentation_mime_type
    subject   = "pubsub-unack-age-above-6h-avg-$${metric.label.subscription_id}"
  }

  enabled = true

  notification_channels = [
    google_monitoring_notification_channel.teams_prod_alerts.id
  ]
}
```

Because each `subscription_id` is evaluated on its own, Cloud Monitoring opens and closes incidents independently per subscription 🎯. Just keep in mind that a long-running outage will also pull the 6-hour average up.

## 💀 Treating Dead-Letter Queues (DLQs) Differently

Lag tolerates headroom during normal processing, but **dead-letter queues** signal failure—messages exhausted retries and hit a DLQ topic.

For DLQ topics (`pubsub.googleapis.com/topic/send_message_operation_count`), skip the `2x` rolling average. Match DLQ topics with a regex on `topic_id` and alert whenever messages are sent (`> 0` over your window) so each affected topic stands out 🚀.

The result: less Terraform boilerplate 👨‍💻, fewer false alarms, and clearer signal when consumers lag or dead-letter messages 📚.