# Neil Watcyn-Palmer Bsc IPMA SAPO SASM

**Founder and architect to a family of domain-specific
"single source of truth" products. Each designed as AI first and held to the same, rigourous
guardrails on costs, security, accuracy. All enforcing data protection compliance.**

Each venture takes the messy reality of one domain — world sport, corporate
emissions, the political record, medical-technology compliance, major losses,
physical commodity trading — and turns it into audited, decision-ready output.
They don't share data; they share a way of working: **govern first, compute in
the open, disclose with a citation.**

```mermaid
flowchart LR
    EXT["EXTERNAL REALITY<br/>vendors · documents · filings · feeds"] --> K(("Connectors"))
    K-->B(("ONE OPERATING MODEL<br/>ingest · govern<br/>compute · disclose"))
    B<--> P0(("Process"))
    G0(("Govern"))
    G1(("Govern"))
    P1["SPORTGRAMME<br/>world sport"]
    P2["SUSTINA<br/>ESG reporting"]
    P3["WM-OS / OPED<br/>political record"]
    P4["MEDTEC COMPLIANCE<br/>med-tech compliance"]
    P5["LARGE LOSS ADJUSTMENT<br/>major losses"]
    P6["DIGASSAY<br/>commodity trading"]
    
    P0 <--> G1 --> P1 & P2 & P3 & P4 & P5 & P6
    P1 & P2 & P3 & P4 & P5 & P6 --> G0
    G0 -->OUT["GOVERNED OUTPUT<br/>dashboards · disclosure · syndication · cited answers"]
    classDef n fill:#D9DDE1,stroke:#39414A,color:#232A31,stroke-width:2px;
    classDef c fill:#2E3A45,stroke:#1B222A,color:#FFFFFF,stroke-width:4px;
    class EXT,P1,P2,P3,P4,P5,P6,OUT n; class B,G0,G1,K,P0 c;
```

## The portfolio

| Product | Git Organisation | Site URL |What it is |Status|
|---|---|---|---|---|
| **Sportgramme** | [sportgramme](https://github.com/sportgramme) |[https://www.sportgramme.com](https://www.sportgramme.com)| The single source of truth for world sport — data, media and market intelligence, unified and syndicated globally |Sponsor opportunities live|
| **Sustina** | [sustina-nrgpix](https://github.com/sustina-nrgpix) |[https://sustina.nrgpix.com](https://sustina.nrgpix.com)| ESG and sustainability reporting for business — one governed data foundation, audited Scope 1, 2 and 3 disclosure delivered as a service |Sponsor opportunities live|
| **WM-OS** | [wm-os-com](https://github.com/wm-os-com) |[https://www.wm-os.com](https://www.wm-os.com)| Continuous political analysis and lobbying monitoring — the public record of Parliament turned into decision-ready intelligence |BLOOMING |
| **OPED** | [oped-wm-os](https://github.com/oped-wm-os) |[https://oped.wm-os.com](https://oped.wm-os.com)| A knowledge base and analysis of the debate shaping political policy and decision-making globally |Sponsor opportunities live|
| **MedTec Compliance** | [MedTec-Compliance](https://github.com/MedTec-Compliance) |[https://precmed.nrgpix.com](https://precmed.nrgpix.com)| Medical-technology regulatory compliance and clinical knowledge, backed by an on-premise, cited-source assistant |BLOOMING |
| **Large Loss Adjustment** | [LargeLoss](https://github.com/LargeLoss) |---| Knowledge and predictive models for major marine, mining and insurance losses |CHRYSALIS |
| **DIGASSAY** | [DIGASSAY](https://github.com/DIGASSAY) |[https://digassay.nrgpix.com](https://digassay.nrgpix.com)| Digital infrastructure for physical commodity trading — contracts, quality, logistics and settlement, with a hash-linked immutable record of the trade lifecycle |BLOOMING|
| **REGKWB** | [REGKWB](https://github.com/REGKWB) | | A regulatory change nowledgebase |GERMINATION|

## One operating model

Every product is built the same way:

- **Governed data first.** Strong controls — default-deny access, centralised
  roles, row-level security, full temporal history, and before/after audit — go
  in *before* the first application table. The data describes identifiable third
  parties and sensitive operations, so GDPR and client confidentiality are
  designed in, not bolted on.
- **A thin, guarded architecture.** React on the browser, a thin ASP.NET Core
  proxy, and C# business logic on AWS Lambda. Secrets and SQL stay behind the
  Lambda boundary; developers never touch the databases directly.
- **An on-premise knowledge base.** Each product runs its own
  retrieval-augmented assistant inside its own boundary, drawing only on vetted
  internal material and citing every answer. Client data and proprietary detail
  are never sent to an external model.
- **Documented as value, not internals.** Capabilities are written as
  *As a / I want / So that* briefs with conceptual diagrams — what a thing does
  and why it matters — for reviewers and partners.


---
Copyright © 2024–2026 Neil Watcyn-Palmer. All rights reserved. Proprietary.
