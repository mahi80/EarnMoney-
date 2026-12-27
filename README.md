# EarnMoney — Initial Product & Business Direction

> **Status:** Concept / discovery stage  
> **Market:** India — NSE equities, Nifty, Bank Nifty and F&O  
> **Initial capital assumption:** ₹5–10 lakh (planning envelope; not a committed spend)  
> **Founder role:** Founder & CTO; market research and compliance expertise to be hired/engaged  
> **Working positioning:** Research-led market intelligence with an AI-powered analytics platform

## 1. Vision

Build a trustworthy Indian market-research and trading-intelligence platform that helps retail investors and active traders understand market conditions, evaluate strategies and manage risk.

EarnMoney should not become another tips channel. Its differentiation should be:
- Transparent, evidence-based research.
- Quantitative analytics and reproducible backtests.
- Useful derivatives and options-chain intelligence.
- AI-assisted explanations grounded in licensed, timestamped market data.
- Clear risk communication, auditability and regulatory discipline.

No guaranteed-return claims, fabricated performance, or pressure to trade.

## 2. Two complementary business lines

### A. Research services
Subject to the appropriate SEBI registration, eligibility, supervision and compliance:
- Equity and sector research.
- Index and derivatives research.
- Research reports with methodology, assumptions, risks and disclosures.
- Documented review and approval before publication.
- Performance tracking that includes costs and clearly stated methodology.

### B. Analytics SaaS
A separately designed software product, with features and marketing reviewed to ensure it does not inadvertently constitute unregistered investment advice or research:
- Market overview and watchlists.
- Technical indicators and configurable scanners.
- Options-chain, open-interest and implied-volatility analytics.
- Strategy payoff visualisation and historical backtesting.
- Trading journal and risk analytics.
- AI market-data copilot for explaining displayed information.

Personalised recommendations, actionable security-specific calls, signals and broker-connected execution are not part of the initial MVP unless and until the relevant regulatory requirements are satisfied.

## 3. Initial customer segments

1. Equity investors who need screening and structured research.
2. Active cash-market traders who need technical and market-breadth analytics.
3. Nifty and Bank Nifty derivatives traders who need options and volatility analytics.
4. Advanced retail users who need backtesting, journaling and risk analysis.

Start with a narrow, useful product for Indian markets. Do not attempt to cover every asset class or build an institutional terminal on day one.

## 4. MVP scope

### P0 — First usable release
- Market dashboard for supported indices and selected equities.
- Watchlists and configurable alerts.
- Technical indicators: VWAP, RSI, moving averages and MACD.
- Options-chain visualisation and OI/IV analytics, where data rights permit.
- Strategy payoff calculator.
- Historical backtesting with transaction costs, slippage assumptions and out-of-sample testing.
- Timestamp and provenance for market data.
- Authentication, basic roles and audit logging.

### P1 — After core validation
- AI copilot grounded only in approved market data and research material.
- Research authoring, review and approval workflow.
- Disclosures and versioned publication history.
- Subscription and entitlement management.
- Trading journal and portfolio-risk views.

### Explicitly out of scope for MVP
- Automated order placement.
- Unreviewed AI-generated buy/sell calls.
- Promises of daily income or guaranteed returns.
- Redistribution of exchange/broker data without explicit commercial rights.
- Expensive tick-by-tick infrastructure before demand is validated.

## 5. Regulatory and data principles

Regulatory classification depends on the actual activity, product functionality, communications and commercial arrangement—not merely the label or disclaimer.

Before monetising any security-specific research or personalised recommendations:
- Obtain advice from a securities-market compliance specialist.
- Determine the applicable SEBI Research Analyst (RA) and/or Investment Adviser (IA) pathway.
- Verify current eligibility, certification, registration, deposit/net-worth, principal officer, supervision, disclosure, recordkeeping, grievance and audit requirements.
- Ensure research is prepared and approved by appropriately qualified and authorised personnel.
- Review advertising, testimonials, performance presentation and client communications.
- Assess retail algorithmic-trading and exchange requirements before any broker-connected automation.

For market data:
- Use historical/sample data only where the licence permits the intended use.
- Obtain written commercial-use and display/redistribution rights from exchanges or authorised vendors.
- Do not assume a broker API permits redistribution or resale.
- Store source, timestamp, entitlement and licence metadata with ingested datasets.

The platform must not present itself as SEBI-registered unless registration is actually granted and applicable conditions are met.

## 6. Proposed architecture

Begin with a modular monolith plus independently running ingestion workers. Avoid premature microservices, Kafka clusters and Kubernetes.

- **Frontend:** React / Next.js.
- **API:** Python + FastAPI.
- **Quant:** NumPy, Pandas and tested indicator/analytics modules.
- **Backtesting:** VectorBT or a custom event-driven engine; include fees, slippage, survivorship and look-ahead-bias controls.
- **Storage:** PostgreSQL; TimescaleDB only if time-series workload justifies it.
- **Cache/queues:** Redis initially.
- **Streaming:** WebSockets; introduce a durable streaming platform only when required.
- **AI:** Hosted LLM with retrieval/tool access restricted to approved, timestamped data.
- **Observability:** Structured logs, metrics, tracing and alerting.
- **Deployment:** Docker on a managed cloud service; Azure or AWS.
- **Security:** RBAC, MFA for privileged users, secrets management, encryption, backups, audit trails and least privilege.

### Logical flow

Market data sources → licensed ingestion and validation → canonical market-data store → quant/analytics engine → research workflow and risk controls → API → web application.

AI is an assistant over validated data; it is not the source of market facts and must not invent prices, option-chain values or performance.

## 7. Lean team

- **Founder & CTO:** Product, architecture, engineering, cloud, security and delivery.
- **Market research lead:** Experienced professional whose qualifications and role meet applicable regulatory requirements.
- **Quant/Python analyst:** Contract initially; analytics, data quality and backtesting.
- **Compliance/legal specialist:** External retainer; regulatory mapping and launch sign-off.
- **Growth/community support:** Part-time after product validation.

Hiring a trader alone does not authorise the company to distribute regulated research or advice.

## 8. Initial budget envelope

Planning allocation for an ₹8 lakh working budget; all amounts are estimates pending vendor quotations and regulatory advice.

| Workstream | Planning amount |
|---|---:|
| MVP development and infrastructure | ₹1,80,000 |
| Data licensing provision | ₹1,00,000 |
| Compliance, legal and registration provision | ₹1,50,000 |
| Research and quant contractors | ₹1,50,000 |
| Brand, website and initial marketing | ₹60,000 |
| Cloud, APIs and software | ₹40,000 |
| Contingency / working capital | ₹1,20,000 |
| **Total** | **₹8,00,000** |

This is not a quote or confirmation that the regulatory allocation is sufficient. Confirm registration-related capital/deposit and market-data costs before committing. If necessary, reduce MVP scope or increase capital; do not compromise compliance.

## 9. Commercial hypotheses to validate

Potential software tiers to test with users:
- Starter: ₹299/month.
- Pro: ₹799/month.
- Quant: ₹1,499/month.

Any research subscription must be separately structured, priced and offered only when the relevant registration and compliance requirements are met. Prices are hypotheses, not validated willingness-to-pay or revenue forecasts.

Track:
- Activation and weekly active usage.
- Trial-to-paid conversion.
- Monthly recurring revenue and churn.
- Data and infrastructure cost per active user.
- Customer acquisition cost and payback.
- Research quality, corrections and complaint rate.
- Backtest reproducibility and live-vs-backtest divergence.

Never use hypothetical backtest results as actual client performance.

## 10. Delivery roadmap

### Days 1–15 — Foundation
- Confirm legal entity and working brand.
- Commission regulatory scoping.
- Interview target users.
- Obtain data-vendor quotations and permitted-use terms.
- Write product requirements and acceptance criteria.

### Days 16–45 — Data and quant foundation
- Build ingestion adapters for permitted datasets.
- Establish canonical instrument and time-series models.
- Implement indicators and options analytics.
- Add backtesting safeguards and test datasets.

### Days 46–75 — SaaS MVP
- Build dashboard, watchlists and scanners.
- Add authentication, RBAC and audit events.
- Add strategy payoff and analytics screens.
- Add monitoring, backups and deployment pipeline.

### Days 76–105 — Research governance and AI
- Build research workflow, review gates and disclosures.
- Add AI explanations grounded in verified data.
- Add publication versioning and audit trail.
- Complete security and data-rights review.

### Days 106–135 — Controlled pilot
- Invite 25–50 users for product feedback.
- Validate usability, data correctness and retention.
- Test willingness to pay for software features.
- Fix reliability and onboarding issues.

### Days 136–180 — Commercial readiness
- Launch permitted SaaS features.
- Launch regulated research only after required approvals and controls are in place.
- Measure acquisition, retention and unit economics.
- Decide whether to expand data coverage or product scope.

Timelines are execution targets; external approvals and vendor onboarding may take longer.

## 11. First engineering milestones

1. Repository conventions, CI, linting, tests and environment configuration.
2. Domain model for instruments, venues, sessions, OHLCV bars and data provenance.
3. Historical data adapter with licence/source metadata.
4. Indicator library with deterministic unit tests.
5. Options-chain normalisation and analytics.
6. Backtesting engine with fees, slippage and bias controls.
7. FastAPI endpoints and React dashboard.
8. RBAC, audit logs, observability and deployment.
9. AI copilot only after reliable data and access controls exist.

## 12. Open decisions

- Confirm legal entity and brand availability.
- Choose Azure or AWS based on cost and operational familiarity.
- Select a licensed data provider after comparing permitted uses and total cost.
- Decide whether the initial public product is analytics-only while RA/IA registration is pursued.
- Confirm research lead credentials and regulatory responsibilities.
- Validate the first customer segment before expanding the roadmap.

---

**Guiding principle:** Build trust before scale. EarnMoney succeeds if users return because the data is reliable, the analytics are explainable, the risks are visible and the product is useful—not because it promises profits.

*This document is a product and business planning draft, not legal, regulatory or investment advice. Obtain current professional advice before offering regulated services.*
