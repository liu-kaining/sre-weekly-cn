---
title: "How to keep GCP load balancers from dropping in-flight requests"
titleCn: "How to keep GCP load balancers from dropping in-flight requests"
url: "https://www.gremlin.com/blog/keep-gcp-load-balancers-from-dropping-requests-connection-draining"
issueNumber: 548
issueDate: "2026-12-21T04:31:37.000Z"
category: "misc"
tags:
  - "sre"
score: 5
summary: "A how-to on properly configuring connection draining. I like this point, that the most important requests are also the most vulnerable: Slow requests fail first. File uploads, report generation, streaming responses, and other long-running endpoints are the most likely to be in progress when an instance disappears, and therefore the most likely to fail. Andre Newman — Gremlin"
summaryCn: "A how-to on properly configuring connection draining. I like this point, that the most important requests are also the most vulnerable: Slow requests fail first. File uploads, report generation, streaming responses, and other long-running endpoints are the most likely to be in progress when an instance disappears, and therefore the most likely to fail. Andre Newman — Gremlin"
commentary: "处理失败，请查看原文。"
publishDate: "2026-12-21T04:31:37.000Z"
---

