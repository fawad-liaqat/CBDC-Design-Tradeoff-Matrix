> Note (November 2026): March 2026 working file, kept for the record. Pakistan pilot status, India circulation and several Pakistan figures were corrected in index.html; see its Sources tab.

# Project 03 — Research Notes / Working Data
## CBDC Design Tradeoff Matrix — Data Collection Log
## Compiled: March 27, 2026

---

## DIMENSION 1: ARCHITECTURE

| CBDC | Model | Infrastructure | DLT Use | Confidence | Source |
|------|-------|---------------|---------|------------|--------|
| eNaira | Two-tier hybrid | DCMS (centralized) by Bitt Inc. | Hyperledger Fabric variant | HIGH | BIS Papers 128; Bitt Inc. documentation |
| Sand Dollar | Two-tier hybrid | Cortex DLT by NZIA/Zynesis | Proprietary DLT (Cortex) | HIGH | BIS othp89; NZIA documentation |
| e-CNY | Two-tier hybrid | Centralized + DLT reconciliation | Hybrid (centralized core, DLT end-of-day) | HIGH | BIS othp89; PBOC publications |
| Digital Rupee India | Two-tier hybrid | Hyperledger Fabric (wholesale) + API (retail) | DLT wholesale only; retail deliberately non-DLT | HIGH | BIS othp89; RBI announcements |
| JAM-DEX | Two-tier hybrid | eCurrency DSC3 (centralized) | No DLT — symmetric key cryptography | HIGH | Kansas City Fed; eCurrency documentation |
| Digital Rupee Pakistan | Two-tier (planned) | Soramitsu platform / Hyperledger Iroha | DLT (Hyperledger Iroha) | MEDIUM | SBP announcement Aug 2025; HRF Tracker |

---

## DIMENSION 2: PRIVACY MODEL

| CBDC | Approach | Anonymity Level | KYC Structure | Confidence | Source |
|------|----------|----------------|---------------|------------|--------|
| eNaira | KYC-tiered | Minimal; CBN sees all transactions | Tier 0: phone only; Tier 1: NIN; Tier 2: BVN; Tier 3: full KYC | HIGH | CBN Guidelines; BIS 128 |
| Sand Dollar | Wallet-tier anonymity | Tier 1: no KYC for small values | Tier 1: none ($500 limit); Tier 2: govt ID ($8K limit); Tier 3: business license | HIGH | BIS othp89; Sand Dollar docs |
| e-CNY | Controlled transparency | "Anonymity for small, traceability for large" | Level 4: phone only (anonymous); Levels 1-3: increasing KYC | HIGH | PBOC white paper 2022 |
| Digital Rupee India | Managed anonymity | Small-value (<₹2,000) token-based anonymity | Threshold-based: small=anonymous, large=full KYC | HIGH | RBI announcements; BIS othp89 |
| JAM-DEX | Privacy-by-default | High for P2P (BOJ cannot identify participants) | Minimal: name, address, taxpayer ID, picture ID | HIGH | BOJ documentation; Kansas City Fed |
| Digital Rupee Pakistan | Privacy-centric (stated) | User data minimization; anonymization techniques | Not publicly disclosed | LOW | Soramitsu documentation; Medium analysis |

---

## DIMENSION 3: OFFLINE CAPABILITY

| CBDC | Offline Support | Mechanism | Limits | Confidence | Source |
|------|----------------|-----------|--------|------------|--------|
| eNaira | Partial (USSD) | USSD code *997# for feature phones | Same tier limits apply | MEDIUM | Nairametrics Aug 2022 |
| Sand Dollar | Yes | Pre-set dollar value loading from ATM; updates on reconnection | Pre-set value limits (not specified) | HIGH | BIS othp89; Sand Dollar website |
| e-CNY | Limited evidence | Not extensively documented | Unknown | LOW | BIS survey data — no explicit confirmation |
| Digital Rupee India | Referenced but unclear | Mentioned in feature set; implementation details sparse | Unknown | LOW | RBI feature announcements |
| JAM-DEX | Not confirmed | Not explicitly mentioned in sources | N/A | LOW | No source confirmation |
| Digital Rupee Pakistan | Planned (Soramitsu) | Smartphones without continuous internet (Soramitsu feature) | Not disclosed | LOW | Soramitsu documentation |

---

## DIMENSION 4: FINANCIAL INCLUSION MECHANISM

| CBDC | Primary Mechanism | Target Population | Key Feature | Adoption Evidence | Confidence | Source |
|------|-------------------|-------------------|-------------|-------------------|------------|--------|
| eNaira | Tiered KYC (Tier 0 minimal) | 38M unbanked Nigerians | Tier 0 requires only phone number | 98.5% wallets unused (IMF WP/23/104) | HIGH | IMF; CBN; BIS 128 |
| Sand Dollar | Geographic reach + low-barrier tiers | Remote island populations (700+ islands) | Tier 1: no KYC, $500 limit; physical card option | <1% of currency in circulation | HIGH | BIS othp89; Central Bank Bahamas |
| e-CNY | Urban-first + welfare integration | Urban consumers initially | Level 4 anonymous wallet; payment integration | 230M wallets but 0.2% of payment volume | HIGH | PBOC; Atlantic Council |
| Digital Rupee India | Programmable transfers + UPI integration | 190M unbanked; welfare recipients | Subhadra Yojana welfare disbursement; Google Pay/PhonePe integration | 6M users; 334% growth YoY | HIGH | RBI; IMF FTN063 |
| JAM-DEX | Minimal KYC + no bank account required | Unbanked Jamaicans (~17% of population) | True P2P without bank account; no fees | ~260K accounts; low merchant acceptance | MEDIUM | BOJ; Kansas City Fed |
| Digital Rupee Pakistan | RAAST integration + agent banking | 100M+ unbanked; 38.3M remittance recipients | Planned: no bank account for basic access; agent network | Pre-launch; no operational data | LOW | SBP; PIDE; Soramitsu |

---

## DIMENSION 5: INTEROPERABILITY

| CBDC | Domestic Integration | Cross-Border | Standards | Confidence | Source |
|------|---------------------|-------------|-----------|------------|--------|
| eNaira | DCMS linked to banking system | Limited; remittance corridors discussed | Not specified | MEDIUM | BIS 128; The Conversation |
| Sand Dollar | ACH integration (incomplete) | Domestic only currently; cross-border under exploration | Not specified | MEDIUM | Central Bank Bahamas; AFI |
| e-CNY | Full domestic payment system integration | Project mBridge ($55.49B cumulative; 95.3% of mBridge volume); retail testing in HK, Macau, Thailand, etc. | ISO 20022 alignment | HIGH | PYMNTS; BIS othp38/115 |
| Digital Rupee India | UPI integration; 19 bank apps | UPI-PayNow (Singapore); BRICS CBDC discussions | UPI protocols | HIGH | RBI; BraveNewCoin |
| JAM-DEX | Banking/POS integration (struggling) | Caribbean cooperation discussions; no mechanism live | Not specified | LOW | BOJ; Ledger Insights |
| Digital Rupee Pakistan | RAAST integration (planned) | Cross-border remittance focus (reduce costs 30%) | Not disclosed | LOW | PIDE; Soramitsu docs |

---

## DIGITAL RUPEE PAKISTAN — DATA GAP REGISTER

| Dimension | What Is Known | What Remains Undefined | Source for Known |
|-----------|--------------|----------------------|------------------|
| Architecture | Two-tier; Soramitsu/Hyperledger Iroha; pilot Sep 2025 | Detailed technical architecture; ledger design; token vs account model | SBP Aug 2025 announcement |
| Privacy | "Privacy-centric" stated; data minimization claimed | Actual KYC tiers; anonymity thresholds; data retention policy | Soramitsu docs; Medium analysis |
| Offline | Soramitsu developing offline features | Mechanism (NFC? USSD? stored value?); limits; fallback design | Soramitsu documentation |
| Inclusion | Targets 100M+ unbanked; RAAST integration; agent model | Wallet tier design; onboarding requirements; language/localization | PIDE; SBP statements |
| Interoperability | Remittance corridor focus; RAAST integration | Cross-border protocol; partner countries; standards adopted | PIDE; news coverage |

---

## ADOPTION METRICS SUMMARY

| CBDC | Launch Date | Wallets | Active Usage | % of Currency | Key Issue |
|------|------------|---------|-------------|---------------|-----------|
| eNaira | Oct 2021 | ~13M (peak) | 1.5% active | 0.36% | 98.5% dormancy |
| Sand Dollar | Oct 2020 | ~138K | Low | <1% | Merchant resistance |
| e-CNY | 2021 rollout | 230M | Low relative to wallets | 0.2% of payments | Promotion-driven wallets |
| Digital Rupee India | Dec 2022 | 6M | Growing; 1M daily tx (peak) | Small | Pilot stage volatility |
| JAM-DEX | Apr 2022 | ~260K | Low | Negligible | Single wallet provider until Aug 2025 |
| Digital Rupee Pakistan | Sep 2025 pilot | N/A | N/A | N/A | Pre-launch |
