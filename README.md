# CBDC Design Tradeoff Matrix

## What This Is

An interactive comparison of six major Central Bank Digital Currency (CBDC) implementations, showing how different central banks made fundamentally different design choices to address the same core problems. This matrix reveals the tradeoffs inherent in CBDC system design.

## Why We Built This

Every CBDC project faces a core question: how do you balance competing objectives? Financial inclusion versus privacy. Offline capability versus security. Fast adoption versus gradual rollout. Different central banks answered these questions differently, creating a natural experiment in CBDC design philosophy.

This matrix captures those decisions systematically, making the underlying tradeoffs visible and comparable.

## The CBDCs Included

The matrix compares design decisions across six operational and pilot CBDC programs:

- **eNaira** (Nigeria) — launched Oct 2021; focused on financial inclusion
- **Sand Dollar** (Bahamas) — launched Oct 2020; geographic reach for island populations
- **e-CNY** (China) — launched 2021; retail payment system integration at scale
- **Digital Rupee India** (RBI) — launched Dec 2022; programmable payments and welfare integration
- **JAM-DEX** (Jamaica) — launched Apr 2022; peer-to-peer without bank accounts
- **Digital Rupee Pakistan** (SBP): pilot announced in 2025 (Soramitsu reported as partner); live status unconfirmed as of 17 November 2026

## Table of Contents

- [What This Is](#what-this-is)
- [Why We Built This](#why-we-built-this)
- [The CBDCs Included](#the-cbdcs-included)
- [Key Design Dimensions](#key-design-dimensions)
- [How to Use the Matrix](#how-to-use-the-matrix)
- [What the Data Shows](#what-the-data-shows)
- [Methodology & Confidence](#methodology--confidence)
- [Critical Data Gaps](#critical-data-gaps)
- [References](#references)
- [Contact](#contact)

## Key Design Dimensions

The matrix examines five critical design dimensions where CBDC choices diverge:

### 1. **Architecture**

How is the system built, and what technology does it use?

- **Central vs. distributed**: eNaira uses a centralized system (DCMS), while others use variations of distributed ledger technology
- **DLT adoption**: India chose DLT for wholesale only (not retail), while Nigeria and Pakistan use full DLT implementations
- **Infrastructure choices**: Ranges from proprietary systems (Sand Dollar's Cortex) to open standards (Hyperledger)

**Why it matters**: Architecture determines scalability, resilience, and how easily the system can interoperate with legacy banking infrastructure.

### 2. **Privacy Model**

Who can see transaction data, and how is user anonymity managed?

- **No anonymity** (eNaira): Central bank sees all transactions
- **Tiered anonymity**: e-CNY and India allow small-value transactions to be anonymous, but large transactions are fully traceable
- **Wallet-based anonymity**: Sand Dollar uses KYC tiers with increasing access limits
- **Privacy-by-default** (JAM-DEX): Peer-to-peer transactions are anonymous; only aggregate reporting

**Why it matters**: Privacy design affects regulatory compliance (AML/CFT), user trust, and the central bank's surveillance capabilities.

### 3. **Offline Capability**

Can transactions happen without continuous internet connectivity?

- **No offline support**: e-CNY and India have no confirmed offline mechanisms
- **Limited/partial**: eNaira uses USSD codes for feature phones; Sand Dollar pre-loads values
- **Planned**: Pakistan and Soramitsu are developing offline capability for areas without reliable internet

**Why it matters**: In countries with poor connectivity, offline capability is essential for real financial inclusion.

### 4. **Financial Inclusion Mechanism**

How does the CBDC help unbanked and underbanked populations access the system?

- **Tiered KYC**: eNaira's Tier 0 requires only a phone number; Tier 3 requires full documentation
- **No bank account required**: JAM-DEX allows true peer-to-peer use without accessing the banking system
- **Programmable transfers**: India uses e-Rupee for welfare disbursement integration
- **Agent banking**: Pakistan plans to use retail agents as on-ramps

**Why it matters**: Inclusion mechanisms determine whether a CBDC actually reaches unbanked populations or just adds another option for those already in the financial system.

### 5. **Interoperability**

How does the CBDC integrate with domestic payment systems and cross-border flows?

- **Domestic payment system integration**: India fully integrated with UPI; eNaira integration incomplete
- **Cross-border ambitions**: e-CNY is live in mBridge; others are still in discussion phase
- **Standards adoption**: Varying approaches to ISO 20022 and international standards

**Why it matters**: Interoperability determines whether the CBDC fragments the payment ecosystem or unifies it.

## How to Use the Matrix

### 1. Open the Interactive Dashboard

Open `cbdc_matrix.html` in your browser. The dashboard is interactive with:

- **Tabbed navigation** to view each design dimension separately
- **Filter controls** to compare specific CBDCs side-by-side
- **Clear visual indicators** of design choices and confidence levels

### 2. Read the Full Data

See `research_notes.md` for the underlying data table and sources for each claim.

### 3. Understand the Confidence Levels

Each data point is tagged with confidence (HIGH, MEDIUM, LOW):

- **HIGH**: Multiple official sources; confirmed by central bank announcements
- **MEDIUM**: Some sources, or partially publicly available information
- **LOW**: Single source, limited public disclosure, or active development status

### 4. Explore Individual Dimensions

Each dimension tab shows a different aspect of the design space. Use them to:

- Compare how two CBDCs answered the same design question
- Understand the space of possible design choices
- Identify why a particular CBDC made its choice

## What the Data Shows

### Key Patterns

**1. No Perfect Tradeoff**: No CBDC successfully optimized all five dimensions. Examples:

- eNaira prioritizes inclusion (Tier 0 KYC) but suffers from massive dormancy (98.5% inactive wallets)
- e-CNY achieves scale (230M wallets) but primarily through promotional campaigns, not organic adoption
- India combines inclusion with programmable features but remains in pilot phase
- JAM-DEX maximizes privacy but has struggled with merchant adoption

**2. Architecture Divergence Despite Shared Problems**: All six CBDCs serve similar markets, yet:

- Nigeria chose centralized DCMS; Pakistan chose Hyperledger Iroha
- India deliberately avoided DLT for retail while others use it universally
- Jamaica avoids traditional banking integration; China integrates deeply

This divergence reflects different policy priorities, not technical necessity.

**3. Adoption Reality vs. Ambition**:

- eNaira: about 98.5% of wallets unused in any given week (IMF WP/23/104, as reported by Ledger Insights, 22 May 2023)
- Sand Dollar: 138K wallets; <1% of currency in circulation
- e-CNY: 230M wallets; 0.2% of payment volume
- India: retail e-rupee in circulation fell about 24% in FY 2025-26 to Rs 771.66 crore (RBI Annual Report 2025-26, as reported by Business Standard, 29 May 2026). The March 2026 figures (6M users, 334% growth in FY25) are not re-checked.

High wallet counts do not translate to active use. Adoption is the hardest problem.

### Critical Observations

- **Privacy choices have real costs**: eNaira's transparency enables compliance but reduced user trust. JAM-DEX's privacy improves user comfort but complicates regulatory monitoring.
- **Offline capability matters for real inclusion**: Pakistan's planned focus on offline access reflects realistic assessment of connectivity in rural areas.
- **Interoperability is incomplete everywhere**: Even e-CNY, the most mature system, required years to build domestic integration.
- **The inclusion problem is unsolved**: Despite design features intended for the unbanked, most CBDCs show low or dormant usage among target populations.

## Methodology & Confidence

### How We Built This Matrix

1. **Source Collection** (March 2026)
   - Official central bank announcements and white papers
   - BIS papers, surveys, and quarterly reviews
   - Technical documentation from platform providers (Soramitsu, Hyperledger, eCurrency, NZIA)
   - Academic analysis and IMF working papers
   - News coverage and implementation reports

2. **Data Standardization**
   - Extracted comparable data points across all six CBDCs
   - Noted where data was not publicly available
   - Tagged confidence levels for each claim
   - Recorded source references for verification

3. **Dimension Selection**
   - Chose dimensions where design choices are observable and consequential
   - Focused on decisions that reflect tradeoffs rather than inevitable requirements
   - Ensured each dimension is comparable across all six CBDCs

### Confidence Ratings

- **HIGH**: Official central bank documentation + multiple independent sources + implementation confirmation
- **MEDIUM**: Official documentation OR multiple news sources; some interpretation required
- **LOW**: Single source or early-stage project; subject to change; limited public information

## Critical Data Gaps

Some dimensions remain undefined for certain CBDCs, particularly Pakistan's Digital Rupee (pre-launch):

| Dimension             | Gap                                              | Reason                                                |
| --------------------- | ------------------------------------------------ | ----------------------------------------------------- |
| Architecture Details  | Pakistan: ledger design, token vs. account model | Pilot phase; not yet publicly detailed                |
| Privacy Policy        | Pakistan: KYC tiers, anonymity thresholds        | Not disclosed                                         |
| Offline Mechanism     | Most CBDCs: actual implementation details        | Under development; technical approaches not finalized |
| Real Adoption Drivers | All CBDCs: why users actually choose to use it   | Limited longitudinal data; adoption is recent         |
| Cross-border Plans    | Most CBDCs: bilateral corridor timelines         | Under negotiation; not publicly announced             |

These gaps reflect the reality that CBDC design is still evolving.

## Files in This Repository

- **`cbdc_matrix.html`** — The interactive matrix. Open in any modern web browser to explore the data with filters, tabs, and navigation.
- **`research_notes.md`** — Full data tables for each dimension with sources cited. Use this to verify specific claims or see the raw comparison data.
- **`sources.md`** — Complete bibliography of sources used, organized by CBDC and dimension.
- **`README.md`** — This file. Explains why the matrix exists, how it was built, and what it reveals.

## How to Interpret Confidence Levels

When reading the matrix, you'll see confidence tags. Understand what they mean:

- **HIGH confidence**: Multiple official sources agree. The central bank has confirmed this in announcements or technical documentation. This is a reliable design choice.
- **MEDIUM confidence**: Information is from official sources but interpretation is required, or multiple secondary sources confirm it but official documentation is limited.
- **LOW confidence**: Single source, the CBDC is still in early development, or claims are based on news reporting rather than official documentation. Use with caution; may change.

## Key Questions the Matrix Answers

**For central banks considering CBDC:**

- How have other CBDCs balanced privacy and compliance?
- What offline mechanisms are feasible at scale?
- How should I structure KYC for real inclusion?
- What technology choices enable or constrain interoperability?

**For researchers and analysts:**

- What design patterns are emerging across CBDCs?
- Where do CBDCs agree on approach, and where do they diverge?
- Do design choices correlate with adoption success?
- What tradeoffs are unavoidable?

**For technologists:**

- What architectural choices are being made at scale?
- How are different central banks implementing privacy controls?
- What standards are gaining adoption?
- Where is technology the constraint vs. policy choice?

## Limitations & Caveats

1. **Data currency**: CBDC design evolves rapidly. This matrix reflects information available as of March 2026. Implementations may have changed since publication.

2. **Public information only**: Much CBDC development happens in closed technical working groups. This matrix reflects only publicly available design decisions.

3. **Simplification**: Five dimensions cannot capture the full complexity of CBDC design. Additional dimensions (tokenomics, governance, disaster recovery, etc.) are equally important but not included here.

4. **Interpretation dependency**: Some design dimensions require interpretation of incomplete or ambiguous source material. See confidence levels and source citations.

5. **Pakistan data is prospective**: a pilot was announced in 2025, but I could not confirm that it is live (checked 17 November 2026; the SBP's FY26 payment systems review does not mention it). The matrix reflects stated plans, not implemented features.

## References & Sources

See `sources.md` for a complete bibliography. Key source categories:

**Official Central Bank Documentation:**

- State Bank of Pakistan announcements and CBDC whitepapers
- Reserve Bank of India RBI announcements and technical specifications
- Bank of Jamaica CBDC design documents
- People's Bank of China CBDC publications
- Central Bank of Nigeria eNaira documentation
- Central Bank of The Bahamas Sand Dollar documentation

**International Standards & Analysis:**

- Bank for International Settlements (BIS) papers and reports
- BIS-CPMI working groups on CBDC design
- IMF working papers on CBDC and financial inclusion
- Federal Reserve system reports

**Technical Platform Documentation:**

- Soramitsu Hyperledger Iroha documentation
- Hyperledger Fabric specifications
- eCurrency and NZIA proprietary systems documentation

**Secondary Analysis:**

- Atlantic Council CBDC tracker
- PYMNTS intelligence
- Academic CBDC research
- News coverage of CBDC implementations

## Contact & Feedback

This matrix was created as a research tool to make CBDC design choices comparable and visible.

- **Questions about the data?** See `research_notes.md` and `sources.md` for full citations.
- **Spot an error?** The data reflects publicly available information as of March 2026, with the Pakistan status, India circulation and several Pakistan figures updated in November 2026. If you have updated information, submit it with sources.
- **Want to add a dimension?** The matrix focuses on dimensions where choices are observable and consequential. New dimensions should fit that criterion.

---

**To use this matrix effectively:**

1. Read this README to understand why each dimension matters
2. Open `index.html` to explore the interactive data
3. Reference `research_notes.md` for raw data and sources
4. Check confidence levels before drawing conclusions
5. Remember: This is a snapshot of rapidly evolving systems

Last updated: November 2026. The interactive page's Sources tab is the current source list (entries 26 to 34 added in November 2026). `sources.md` and `research_notes.md` are the March 2026 working files and are not updated.
