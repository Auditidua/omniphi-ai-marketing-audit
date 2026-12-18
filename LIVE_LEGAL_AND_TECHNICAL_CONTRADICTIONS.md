# Forensic Audit: Internal Legal, Billing & Technical Contradictions

**Subject Entity:** Algoriphi, Inc. (DBA OmniPhi Inc / `omniphi.ai` / `omniphi.tech` | Delaware File `#10476914`)  
**Sources Audited:** `omniphi.ai/disclaimer` (Sept 25, 2025), `omniphi.ai/legal/terms` (Aug 23, 2026), `omniphi.ai/legal/refunds` (Sept 1, 2026), and July–October 2026 press statements.

---

## 1. The "Do Not Execute Trades" Legal Contradiction

* **Marketing Claim:** OmniPhi promotes an autonomous agent ("Phi") for live, broker-connected execution across Alpaca, OANDA, Coinbase, and Binance.
* **Governing Disclaimer (`omniphi.ai/disclaimer`, Section 6):** Explicitly states that AI outputs—including legacy *"AI Economist"* tools—are probabilistic, are not trading instructions, and **do not execute trades**.
* **Audit Findings:**
  1. **Functional Contradiction:** The governing disclaimer denies live trade execution, clashing directly with product marketing.
  2. **Template Artifacts:** Mentioning unlaunched *"AI Economist"* tools shows the Sept 25, 2025 text was carried over from an earlier prototype without legal review.

---

## 2. Monetizing the "Closed Beta" & Waitlist Demotion Hook

* **Marketing Narrative:** OmniPhi portrayed its platform throughout 2026 as an invite-only closed beta with a 6,000–7,000 user waitlist ahead of a January 2027 rollout.
* **Live Billing Rules (`omniphi.ai/legal/refunds`, Sept 1, 2026):**
  * **Upfront Billing on Execution Tiers (Section 2):** Only the lowest *"monthly, base-compute AI Research"* plan offers a 7-day trial (capped at **3,000 LLM credits**). **AI Agentic** (live execution), annual plans, and higher compute tiers have **no trial** and charge immediately at checkout.
  * **Waitlist Demotion Penalty (Section 4):** Canceling during the 7-day *AI Research* trial wipes the user's workspace and returns their account to its waitlist spot.
  * **No Prorated Refunds:** Post-billing cancellation stops future renewals only, with zero prorated refunds.
* **Regulatory Significance:** Using a waitlist simultaneously as a pay-to-skip-the-line Stripe checkout and a demotion threat against canceling users creates an artificial-scarcity dark pattern and explains OmniPhi's Oct 30, 2026 claim of pre-Beeks revenue.

---

## 3. Undisclosed Broker Affiliate / CPA Kickbacks

* **Governing Disclaimer (`omniphi.ai/disclaimer`, Section 9):** Discloses that Algoriphi may receive affiliate commissions or CPA/CPL payouts when users click links or sign up with featured partners.
* **Audit Findings:** Earning CPA kickbacks from partner brokers (`OANDA, Alpaca, Kraken, Binance, Coinbase`) while providing an AI agent that routes retail capital to those brokers creates an undisclosed inducement conflict under SEC, FINRA, and CSA rules.

---

## 4. Conflicting Liability Caps & Entity Name Drift

* **Liability Cap Mismatch:** `omniphi.ai/disclaimer` (Sept 25, 2025) caps liability at the greater of **USD $100** or **3 months** of fees, whereas `omniphi.ai/legal/terms` (Aug 23, 2026) caps liability at **12 months** of fees. Both shift 100% of AI and API trading losses onto the user.
* **Corporate Name Drift:** Footers and releases inconsistently cite **Algoriphi, Inc.** (`omniphi.tech`), **Algoriphi Inc DBA OmniPhi Inc** (`legal/refunds`), and **OmniPhi inc.** (July 2026 Accesswire).

---

## 5. Technical Impossibility: `<50ms` Latency & Backtests

* **Latency Claim (July 27, 2026 Wire):** Claims broker-colocated VMs execute orders in **under 50 milliseconds**.
* **Architectural Reality:**
  1. **Multi-Second Inference Bottleneck:** Querying **Perplexity AI** for web context alongside **Alpha Vantage / FRED** feeds and multi-step LLM reasoning requires **1,500 ms to 10,000+ ms**—two orders of magnitude slower than 50 ms.
  2. **Retail Gateway Limits:** Retail REST/WebSocket broker endpoints process orders through centralized queues rather than institutional FIX matching engines.
  3. **Unverified Backtests:** Promotional clips (July 28, 2026) highlight a BTC agent showing a **91.2% return and 2.15 Sharpe ratio** without adjacent net-of-fee or look-ahead bias disclosures required under SEC Marketing Rule `206(4)-1` and FTC guidelines.
