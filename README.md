# Parallaxe

**Exploring how complex environmental data can be turned into transparent, decision-support products.**

Parallaxe is an experimental data-product project focused on a simple question:

> How can physical environmental signals become useful inputs for financial and operational decisions?

The first area explored is **groundwater risk in France**, using public hydrological, industrial and company data.

Rather than attempting to produce a definitive financial risk score, Parallaxe follows an iterative approach:

**physical signal → exposure hypothesis → product prototype → learning**

The project is designed around explicit assumptions, explainable indicators and progressive testing.

→ [Download the Product Case Study (PDF, French)]([https://github.com/wrdvz/parallaxe/blob/main/260901_Parallaxe%20-%20Product%20Case%20Study.pdf](https://github.com/wrdvz/parallaxe/blob/d8d8d47ee3f3bcb7828e1cbed97ef3ac17c45103/260901_Parallaxe%20-%20Product%20Case%20Study.pdf))

---

## The product stack

Parallaxe currently consists of three complementary repositories.

### 1. Groundwater trends in France
[`parallaxe-groundwater-france-trends`](https://github.com/wrdvz/parallaxe-groundwater-france-trends)

Builds the underlying long-term groundwater signal.

The project analyses 20 years of groundwater observations across more than 1,000 monitoring stations and explores how point-based measurements can be aggregated into a physically meaningful representation of groundwater trends.

Key methodological choices include:

- station selection and data quality
- long-term trend estimation
- hydrogeological spatial aggregation using BDLISA
- explicit treatment of coverage and methodological limitations

→ [Explore the interactive map](https://wrdvz.github.io/parallaxe-groundwater-france-trends/)

---

### 2. Industrial groundwater exposure
[`parallaxe-icpe-groundwater-exposure`](https://github.com/wrdvz/parallaxe-icpe-groundwater-exposure)

Connects the physical groundwater signal with industrial activity.

The repository combines:

- groundwater trends
- groundwater withdrawal pressure
- ICPE / Georisques facility data
- sector enrichment
- company and establishment identifiers

Its purpose is to build a contextual exposure layer that can help identify industrial sites requiring further investigation.

The output should be interpreted as a **screening signal**, not as a complete financial risk model.

→ [Explore the industrial exposure map](https://wrdvz.github.io/parallaxe-icpe-groundwater-exposure/)

---

### 3. Groundwater Risk Engine
[`parallaxe-groundwater-risk-engine`](https://github.com/wrdvz/parallaxe-groundwater-risk-engine)

The product layer of the stack.

The application is designed to help investors, insurers, lenders and due-diligence teams:

- search for companies and establishments
- identify relevant physical sites
- screen them against groundwater exposure signals
- rank sites by investigation priority
- understand why a site has been flagged

The current focus is on building an explainable, search-first workflow rather than a complex GIS interface.

→ [Open the Groundwater Risk Engine](https://parallaxe-groundwater-risk-engine.pages.dev/)

---

## Product case study

Parallaxe also serves as a case study in product discovery and reasoning under uncertainty.

The full case study documents how the project evolved from an initial question to successive data-product hypotheses, prototypes and methodological revisions.

→ [Download the Product Case Study (PDF, French)]([https://github.com/wrdvz/parallaxe/blob/main/260901_Parallaxe%20-%20Product%20Case%20Study.pdf](https://github.com/wrdvz/parallaxe/blob/d8d8d47ee3f3bcb7828e1cbed97ef3ac17c45103/260901_Parallaxe%20-%20Product%20Case%20Study.pdf))

---

## Product approach

Parallaxe started as a mapping exercise and progressively evolved into a product discovery project.

The main learning has been that the quality of a data product does not depend only on the quality of its underlying data.

It also depends on making explicit:

- what decision the product is intended to support
- which information is missing
- which assumptions connect the data to that decision
- where uncertainty remains
- which assumption should be tested next

The development process therefore follows a simple loop:

**Question → Hypothesis → Prototype → Learning → Iteration**

When an assumption proves too weak to support a decision, the objective is not to hide the uncertainty behind a more complex model, but to revise the product.

---

## Data sources

The project primarily relies on French public datasets, including:

- **ADES / Hubeau** — groundwater monitoring observations
- **BDLISA** — hydrogeological reference entities
- **BNPE** — groundwater withdrawals
- **ICPE / Georisques** — regulated industrial facilities
- **SIRENE / SIRET** — company and establishment resolution

---

## Current status

Parallaxe is an **experimental product case study**, not a production-grade risk model.

Current work focuses on:

1. improving the reliability of site-level exposure hypotheses
2. making methodological assumptions explicit and auditable
3. testing whether the resulting signals are useful to investment, insurance and risk professionals
4. turning analytical outputs into a simple investigation workflow

---

## Why I built it

After working for five years on ESG data products for institutional investors, I became increasingly interested in a recurring problem:

**How do we turn complex, imperfect data into information robust enough to support a decision?**

Parallaxe is a hands-on exploration of that question through data, modelling and product discovery.

---

## Author

**Edward Vizard**

Product & Data Strategy | Finance, ESG & AI

[GitHub](https://github.com/wrdvz)
