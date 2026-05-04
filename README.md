# 👤 End User Experience (EUX) Scoring

> Quantifying digital experience for enterprise business users across locations and applications using Cisco ThousandEyes telemetry — built at Verizon Business Group

---

## 🔍 Problem

Network metrics tell you what the network is doing. They do not tell you what the user is experiencing.

A network can look healthy on raw metrics — latency within range, packet loss low — while users are experiencing application failures, slow page loads, or broken SIP calls. The gap between network health and user experience was invisible.

**The ask:** Build a scoring system that quantifies actual digital experience per user, per application, per location — combining network metrics with application-layer error signals into a single normalized score that operations teams can act on.

---

## 🏗️ Approach

Built a hierarchical experience scoring model using Cisco ThousandEyes telemetry that produces a normalized 0–100 score at test, application, and location levels.
100 = Perfect experience
0 = Complete failure

### Score Aggregation Hierarchy
Individual Test Score
↓ lowest test score wins
Application Score
↓ lowest application score wins
Location Score

Worst-case propagation — a single failing test pulls the entire application score down. This reflects real user experience: one broken application ruins the session regardless of how well everything else is working.

---

## ⚙️ How It Works

### Step 1 — Data Ingestion

**ThousandEyes test types supported:**

| Test Type | Network Metrics | Error Metric |
|---|---|---|
| Network Test | latency, jitter, loss | — |
| HTTP Test | latency, jitter, loss | httpError |
| Transaction Test | latency, jitter, loss | transactionError |
| DNS Test | latency, jitter, loss | dnsError |
| SIP Test | latency_voice, jitter_voice, loss_voice | — |
| API Test | latency, jitter, loss | apiError |
| FTP Test | latency, jitter, loss | ftpError |
| Page Load Test | latency, jitter, loss | pageLoadError |

---

### Step 2 — Metric Processing

**Continuous metrics** (latency, jitter, loss):
- Multiple tests in same hour → **mean value** taken
- Passed through logistic transformation → 0–1 probability score
- Higher probability = worse performance

**Binary error metrics** (httpError, dnsError, etc.):
- Multiple tests in same hour → **maximum value** taken
- If any test in the hour failed → counts as failure
- Passed through directly as 0 or 1

---

### Step 3 — Score Calculation

```python
score = 100
for prob in metric_probabilities:
    score *= (1 - prob)
```

- Multiplicative formula — any single severe metric can collapse the score
- Lower probability = better performance = higher final score
- Each metric contributes independently — no single metric dominates unless it's severe

---

### Step 4 — Output

**Per test output fields:**

| Field | Description |
|---|---|
| score | Final experience score (0–100) |
| jitter | Raw hourly average |
| delayIncrease | Raw hourly average latency |
| loss | Raw hourly average packet loss |
| jitterProb | Jitter transformed to 0–1 probability |
| delayIncreaseProb | Latency transformed to 0–1 probability |
| lossProb | Loss transformed to 0–1 probability |
| *Error fields | Binary 0 or 1 per error type |
| location | Agent/location identifier |
| application | Application name |
| version | Model version |
| time_unix_nano_ts | Hourly timestamp |

---

## 📊 Key Functions

| Function | Purpose |
|---|---|
| `validateInput()` | Checks for missing fields and numeric types |
| `probTransform()` | Applies logistic transformation to continuous metrics |
| `probNoTransform()` | Copies binary error metrics without transformation |
| `health_score()` | Core function — generates final score from all metrics |

---

## 📈 Scale

| Dimension | Value |
|---|---|
| Telemetry source | Cisco ThousandEyes |
| Test types supported | 8 (Network, HTTP, Transaction, DNS, SIP, API, FTP, Page Load) |
| Score range | 0–100 |
| Aggregation cadence | Hourly |
| Hierarchy levels | 3 (test → application → location) |

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Language | Python |
| Data processing | Pandas, NumPy |
| Telemetry source | Cisco ThousandEyes |
| Data warehouse | GCP BigQuery |
| Reporting | Looker Studio |

---

## ✅ Results

- Enabled quantitative end-user experience tracking across enterprise customer locations
- Delivered insights **20% faster** through automated scoring vs manual metric review
- Supported faster triage of performance degradation — pinpointing which metric or application caused a score drop
- Gave operations teams a single defensible number per location per hour instead of raw metric tables

---

## 💡 What I Learned

> The multiplicative scoring formula means a single severe metric can collapse the entire score — which is exactly right. One broken application ruins the user's session regardless of everything else working.

The most important design decision was worst-case propagation up the hierarchy. Averaging scores across tests would hide real failures. Taking the minimum ensures that if one test fails, the application score reflects that failure — not the average of everything else that happened to be working.

---

## 📝 Note on Code

This system was built on proprietary ThousandEyes telemetry at Verizon Business Group and cannot be shared publicly. A working recreation using public network datasets is coming soon — demonstrating logistic metric transformation, multiplicative scoring, and hierarchy aggregation end to end.

---

*Built and owned at Verizon Business Group — VBG Product AI/ML Team*
