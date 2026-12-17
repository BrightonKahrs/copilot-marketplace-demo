---
name: azure-resilience-review
description: Review a synthetic Azure design for failure domains, recovery objectives, and failover assumptions.
---

# Azure resilience review

Use only synthetic or public examples in external tool calls.

1. State the availability objective, recovery time objective, and recovery point objective. Mark unspecified objectives as open decisions.
2. Walk through a component outage, zone outage, and regional outage. Describe detection, recovery ownership, data loss exposure, and verification for each.
3. Check any claims about replication or failover against Microsoft Learn. Distinguish supported behavior from behavior that would need testing.
4. Return three prioritized findings and a small recovery drill plan. Do not execute the drill or modify cloud resources.
