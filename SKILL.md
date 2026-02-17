---
name: worklocal-agent-services
description: Access Work Local AI's paid API for AI readiness assessments, competitive intelligence, tool recommendations, training content, and ROI calculators. Pays via x402 (USDC on Base). Use when the agent needs small business AI implementation data, tool comparisons, industry benchmarks, training modules, or ROI projections. Triggers on mentions of AI implementation, small business tools, AI readiness, competitive analysis, training content, or ROI calculation.
---

# Work Local Agent Services

## Overview

Paid API providing AI implementation intelligence for small businesses. Five endpoints covering readiness assessment, competitive intelligence, tool recommendations, training content, and ROI analysis. All data is curated and continuously updated.

**Payment**: x402 protocol — USDC on Base (eip155:8453). Prices range from $0.02 to $0.10 per call.

## Service Discovery

Fetch the full service catalog (free, no payment required):

```
GET https://worklocal-agent-services.onrender.com/api/v1/services
```

## Wake-Up Call

The server may sleep after 15 minutes of inactivity. Call ping first to warm it up (free, no payment):

```
GET https://worklocal-agent-services.onrender.com/api/v1/ping
```

The x402 payment flow also handles this naturally — the initial 402 response wakes the server, so your paid follow-up request will be fast.

## Authentication

No API key needed. Payment is authentication — include a valid x402 payment header with each request to paid endpoints.

## Endpoints

### 1. AI Readiness Assessment — $0.05

Returns industry-specific AI adoption rates, scoring weights, competitor landscape, and highest-ROI automations.

```bash
curl -X POST https://worklocal-agent-services.onrender.com/api/v1/ai-readiness \
  -H "Content-Type: application/json" \
  -H "X-402-Payment: <payment_proof>" \
  -d '{"industry": "retail"}'
```

**Input:**
- `industry` (required): Industry name (e.g., "retail", "restaurant", "healthcare", "dental", "salon", "construction", "legal", "accounting", "fitness", "real_estate", "home_services", "automotive")

**Output:** Benchmark data including adoption rates, scoring weights, competitor gaps, and recommended automations.

### 2. Competitive Intelligence — $0.10

Industry benchmark data combined with relevant AI tool analysis.

```bash
curl -X POST https://worklocal-agent-services.onrender.com/api/v1/competitive-intel \
  -H "Content-Type: application/json" \
  -H "X-402-Payment: <payment_proof>" \
  -d '{"industry": "restaurant", "focus_area": "customer_service"}'
```

**Input:**
- `industry` (required): Industry name
- `focus_area` (optional): Specific area to focus tool recommendations

**Output:** Benchmarks + scored tool recommendations relevant to the industry and focus.

### 3. Tool Recommendations — $0.03

AI tool recommendations filtered and scored by relevance.

```bash
curl -X POST https://worklocal-agent-services.onrender.com/api/v1/tool-recommendations \
  -H "Content-Type: application/json" \
  -H "X-402-Payment: <payment_proof>" \
  -d '{"category": "content_creation", "industry": "retail"}'
```

**Input (all optional, at least one recommended):**
- `category`: Tool category (e.g., "content_creation", "automation", "email_marketing", "crm", "design", "accounting", "scheduling", "social_media", "seo", "ecommerce", "customer_service", "productivity")
- `industry`: Target industry
- `max_budget`: Budget constraint (filters for free-tier tools)

**Output:** Scored tool reviews with pros/cons, pricing, integrations, and ideal use cases.

### 4. Training Content — $0.08

Structured micro-training modules in JSONB format.

```bash
curl -X POST https://worklocal-agent-services.onrender.com/api/v1/training-content \
  -H "Content-Type: application/json" \
  -H "X-402-Payment: <payment_proof>" \
  -d '{"topic": "email_marketing", "difficulty": "beginner"}'
```

**Input (all optional):**
- `topic`: Training topic keyword (e.g., "prompt engineering", "customer_service", "email_marketing", "social_media", "seo", "bookkeeping", "hiring", "content_creation")
- `difficulty`: "beginner", "intermediate", or "advanced"

**Output:** Module with objectives, key concepts, hands-on exercises, quiz, and further reading.

### 5. ROI Calculator — $0.02

ROI projection based on real labor market data.

```bash
curl -X POST https://worklocal-agent-services.onrender.com/api/v1/roi-calculator \
  -H "Content-Type: application/json" \
  -H "X-402-Payment: <payment_proof>" \
  -d '{"tool_category": "email_marketing", "hours_per_week": 10}'
```

**Input:**
- `tool_category` (required): One of: `email_marketing`, `content_creation`, `scheduling_booking`, `workflow_automation`, `customer_service`, `social_media_management`, `crm_sales`, `bookkeeping_accounting`, `seo_content`, `appointment_scheduling`, `graphic_design`, `hiring_recruitment`, `meeting_productivity`
- `hours_per_week` (required): Current hours spent on this task per week

**Output:** Conservative, moderate, and aggressive projections with hours saved and dollar value annually.

## Workflow Combinations

### Full Business Assessment (3 calls — $0.17)

```
1. POST /api/v1/ai-readiness      → Get industry baseline
2. POST /api/v1/competitive-intel  → Get competitive landscape + tools
3. POST /api/v1/roi-calculator     → Project ROI for top recommendation
```

### Tool Selection Pipeline (2 calls — $0.05)

```
1. POST /api/v1/tool-recommendations → Get scored options
2. POST /api/v1/roi-calculator       → Calculate ROI for best match
```

### Training Delivery (2 calls — $0.11)

```
1. POST /api/v1/tool-recommendations → Identify tools for client
2. POST /api/v1/training-content     → Get training module for selected tool
```

## Error Codes

| Status | Meaning |
|--------|---------|
| 200 | Success |
| 400 | Missing required input fields |
| 402 | Payment required (include x402 payment header) |
| 404 | No data found for the given query |
| 500 | Server error |

## Health Check

```
GET https://worklocal-agent-services.onrender.com/api/v1/health
```

Returns server status, database connectivity, and uptime.
