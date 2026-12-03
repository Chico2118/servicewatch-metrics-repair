# Alert Review

### 1. Signal Interpretation & Error Percentages

- **Baseline Error Rate:** ~0.5% - 1.0% (normal operational traffic)
- **Incident Windows:** Error rates spiked across consecutive windows to >5.0% (sustained anomaly observed exceeding baseline thresholds).

### 2. Proposed Alerting Policy

- **Metric / Threshold:** Error rate > 5.0% (`(failed / total_requests) * 100 > 5`)
- **Duration / Window:** Sustained for 3 consecutive 1-minute windows (3 minutes)
- **Severity:** P2 (High / Warning) - escalate to P1 (Critical) if error rate exceeds 15%
- **Owning On-Call Role:** Backend Service / SRE On-Call Engineer
- **Justification against paging on one-off failures:**
