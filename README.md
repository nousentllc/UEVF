# Unified Energy Valuation Framework (UEVF)

## Research guide

Reviewed 23 December 2026 · [Manuscript equations (2) and (3)](https://github.com/nousentllc/UEVF/blob/55ccee76173f300948586b1b7362f2938f406d99/UEVF.tex#L1072-L1124) · [Python calculation](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/530929e311691c9fa5a1f2c4c9ac40002ff5356f/uevf/ascde.py#L9-L39)

### Manuscript and publication

The [foundational manuscript](UEVF.tex) defines **Adjusted System-Level Cost of Delivered Electricity (ASCDE)**. This repository provides the source and [bibliography](references.bib). The [catalog](docs/ARTIFACT_CATALOG.md) records the PDF build gap.

### Findings and implications

Dispatch, fuel, storage, transmission and reliability change the cost of serving load. The framework adjusts that cost for the timing of output. Two resources with the same generation cost can therefore rank differently.

### Verification and Lean coverage

The derivation uses cost accounting. No Lean proof accompanies these equations. A comparison needs consistent units, explicit cost allocations and an identified reference system.

### Negative results and counterexamples

The [modeling stack](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/530929e311691c9fa5a1f2c4c9ac40002ff5356f/uevf/ascde.py#L9-L39) also labels a column `ASCDE`. It divides expected outage cost by adjusted capacity, yielding dollars per adjusted MW over the study period. That column cannot substitute for the paper’s dollars per value-adjusted MWh.

### Open questions

How much does the ranking change when the same resource faces different delivery limits or charging rights? The [planning examples](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/#studies) examine these constraints separately.

### Versions and reproduction

For the [recorded source revision](https://github.com/nousentllc/UEVF/tree/55ccee76173f300948586b1b7362f2938f406d99), keep the logo and bibliography beside the TeX file. The December build log identifies the missing `siunitx` package. Use the [source inventory](docs/artifact-manifest-2026-12-13.json) to match your inputs.

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The committed manuscript sources are indexed with their exact identities. A fresh compiled PDF was not established in this reconciliation; the catalog records the observed dependency or build gap.


![Status](https://img.shields.io/badge/Status-Active_Research-blue) ![License](https://img.shields.io/badge/License-MIT-green) ![Version](https://img.shields.io/badge/Version-1.2.0-orange)

**A Comprehensive System-Cost Approach for the U.S. Power Sector**

The **Unified Energy Valuation Framework (UEVF)** is a first-principles methodology designed to replace traditional Levelized Cost of Electricity (LCOE) with a system-aware valuation metric: the **Adjusted System-Level Cost of Delivered Electricity (ASCDE)**.

UEVF bridges the gap between engineering reliability models (LOLE/EUE) and economic market signals by internalizing the costs of intermittency, congestion, and scarcity risk often externalized by standard metrics.

---

## 🏗️ Core Framework

The framework is composed of six integrated modules that feed into the central ASCDE calculation:

1.  **Dispatch Module:** Probabilistic production cost modeling (PCM) accounting for ramp constraints and start-up costs.
2.  **Fuel Supply Module:** Stochastic fuel price pathways (natural gas, hydrogen) and supply security risk.
3.  **Storage Module:** Chronological state-of-charge modeling, round-trip efficiency ($\eta$), and arbitrage value.
4.  **Transmission Module:** Deliverability factors ($D$), congestion costs, and nodal basis risk.
5.  **Reliability Module:** Monetization of adequacy risk using **Expected Unserved Energy (EUE)** $\times$ **Value of Lost Load (VOLL)**.
6.  **Market Value Module:** Capture-price adjustments via the Value Factor ($v_{\text{val}}$) to account for correlation with system stress.

### Calculating ASCDE

Use one study period, one cost basis and one definition of energy for all resources. Equations (2) and (3) first add costs per generated MWh and then adjust for the market value of that output.

$$
\mathrm{ASCDE}=\frac{C_{\mathrm{LCOE}}+C_{\mathrm{disp}}+C_{\mathrm{fuel}}+C_{\mathrm{stor}}+C_{\mathrm{trans}}+C_{\mathrm{rely}}}{v}
$$

The numerator is in dollars per generated MWh. The value factor $v$ is dimensionless and must be positive for this comparison. For example, a combined cost of USD 60/MWh and a value factor of 0.8 give USD 75 per value-adjusted MWh. If a reliability adjustment includes expected unserved energy times the value of lost load, express that cost on the same energy basis and count it once.

## Key Applications
Interconnection Queue Reform: Prioritizing projects based on their marginal reliability value (MRV) rather than first-come-first-served.

Resource Adequacy (RA) Planning: Moving beyond simple reserve margins to probabilistic shortfall valuation.

Technology Valuation: "Apples-to-apples" comparison of baseload (Nuclear/Gas) vs. intermittent (Wind/Solar) vs. energy-limited (Storage/DR) resources.

## Citation
If you use UEVF in your research or regulatory filings, please cite the foundational paper:

Candler, J. & Uriel. (2025). Unified Energy Valuation Framework (UEVF): A Comprehensive System-Cost Approach for the U.S. Power Sector. Nous Enterprises LLC.

@techreport{candler2025uevf,
  author      = {Candler, Justin and Uriel},
  title       = {Unified Energy Valuation Framework (UEVF): A Comprehensive System-Cost Approach for the U.S. Power Sector},
  institution = {Nous Enterprises LLC},
  year        = {2025},
  note        = {Defines ASCDE, Dispatch, and Market Value Modules}
}

## Related Resources
MISO Planning: MISO LOLE Study Reports

NREL ATB: Annual Technology Baseline

VALCOE: IEA Value-Adjusted LCOE Methodology

Contact & License

Maintainer: Justin Candler (Nous Enterprises LLC) Contact: Nousentllc@gmail.com License: MIT License – Free for academic and non-commercial use with attribution.
