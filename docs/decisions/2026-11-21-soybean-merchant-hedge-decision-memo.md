# Treasury Decision Memo: EUR/USD Hedging Strategy for 182-Day Soybean Receivable

**To:** Chief Financial Officer  
**From:** James Heile  
**Date:** November 21, 2026  
**Subject:** Hedging Recommendation for €13,500,000 Receivable (182-Day Maturity)  

---

## A. Exposure Summary

Our firm holds a **€13,500,000** commercial trade receivable from a German oilseed crusher settling in **182 days** (actual/360 money-market day-count convention). At the November 20, 2026 European Central Bank (ECB) reference spot rate of **1.0990 USD/EUR**, the unhedged receivable carries a baseline value of **$14,836,500.00**.

Because physical soybean merchandising relies on tight basis and processing margins rather than directional currency views, unhedged EUR/USD fluctuations pose a direct risk to realized USD gross profit over the six-month settlement window:

- **Downside Risk (-5% EUR depreciation to 1.0441):** Unhedged USD proceeds drop by **$741,825.00** to **$14,094,675.00**, eroding commercial margin on the shipment.
- **Upside Potential (+5% EUR appreciation to 1.1540):** Unhedged USD proceeds rise by **$741,825.00** to **$15,578,325.00**, creating windfall gains only if the euro strengthens.

---

## B. Hedge Outcomes

All four hedging structures were evaluated at the 182-day maturity using November 20, 2026 market rates—a **4.51%** 1-year U.S. Treasury yield, a **3.00%** 1-year German Bubill yield, and at-the-money option strikes set at the **1.0990** spot rate—alongside indicative bank option premiums carried forward to maturity at the 4.51% USD rate:

- **Forward Contract (Indicative Bank Quote at 1.1705):** Locks in **$15,801,750.00** across all terminal spot outcomes, eliminating currency uncertainty completely and delivering **+$965,250.00** above the unhedged spot baseline ($14,836,500.00)—provided the bank honors the quoted rate upon trade execution.
- **Synthetic Money-Market Hedge:** Borrows **€13,298,308.98** today at 3.00%, converts the loan proceeds immediately at 1.0990 into **$14,614,841.57**, and invests the dollars at 4.51% for 182 days to lock in **$14,948,068.08** (an effective rate of **1.1073 USD/EUR**). Because U.S. interest rates exceed Eurozone rates by 151 basis points, this hedge captures **+$111,568.08** in positive interest carry above current spot without relying on a bank forward quote, though it requires drawing on euro borrowing lines.
- **Purchased Put Option Floor (1.0990 Strike):** Establishes a hard minimum net payout of **$14,568,628.53** after accounting for the **$261,900.00** upfront premium ($0.0194 per euro), which carries a maturity-compounded financing cost of **$267,871.47** ($0.0198 per euro). If the euro strengthens, the option expires unused and participation remains open—yielding **$15,310,453.53** net at a +5% spot rally (1.1540).
- **Written Call Overlay (1.0990 Strike):** Generates **$399,600.00** in upfront premium income ($0.0296 per euro at the bank's bid), which compounds to **$408,711.10** at maturity. While this buffer lifts proceeds at flat or rising spot rates up to a hard ceiling of **$15,245,211.10** (at or above 1.0990), it leaves the receivable exposed to EUR depreciation below 1.0687, falling to **$14,503,386.10** at a -5% spot drop.

| Strategy | Worst-Case (-5% Spot: 1.0441) | Unchanged Spot (1.0990) | Best-Case (+5% Spot: 1.1540) | Upfront Cash Impact |
| :--- | :---: | :---: | :---: | :---: |
| **Unhedged Receivable** | $14,094,675.00 | $14,836,500.00 | $15,578,325.00 | $0.00 |
| **Bank Forward (Quoted 1.1705)** | $15,801,750.00 | $15,801,750.00 | $15,801,750.00 | $0.00 |
| **CIP-Aligned Forward / Money-Market** | $14,948,068.08 | $14,948,068.08 | $14,948,068.08 | $0.00 (FX) / Credit line |
| **Purchased Put Option (1.0990 Strike)** | $14,568,628.53 | $14,568,628.53 | $15,310,453.53 | -$261,900.00 |
| **Written Call Overlay (1.0990 Strike)** | $14,503,386.10 | $15,245,211.10 | $15,245,211.10 | +$399,600.00 |

---

## C. Sensitivity Interpretation

Evaluating performance across a **-5% to +5%** terminal spot range (1.0441 to 1.1540) highlights the core trade-off between locked-in margin protection and asymmetric upside:

- **EUR Depreciation (-5% to 1.0441):** Locked-in hedges outperform decisively. A CIP-aligned forward or money-market hedge holds steady at **$14,948,068.08**, insulating the firm from **$853,393.08** in spot losses relative to an unhedged position ($14,094,675.00). The purchased put option holds its **$14,568,628.53** floor (+$473,953.53 above unhedged), whereas the written call drops to **$14,503,386.10** because its $408,711.10 premium cushion is overwhelmed by the $741,825.00 spot decline.
- **EUR Appreciation (+5% to 1.1540):** Unhedged exposure ($15,578,325.00) and the purchased put option (**$15,310,453.53**) capture the stronger euro, while the written call caps out at **$15,245,211.10** (breaching its 1.1293 superiority threshold over unhedged spot). Against a CIP-aligned forward or money-market lock of **$14,948,068.08**, the put option requires gross proceeds of **$15,215,939.55** ($14,948,068.08 plus the $267,871.47 compounded premium) to break even—meaning terminal spot must rally above **1.1271 USD/EUR** (+2.56% above current spot) before the put outperforms a parity forward or money-market hedge.

---

## D. Recommendation & Covered Interest Parity (CIP) Check

**Primary Recommendation:** **Request an immediate executable requote from the bank on the 182-day forward. If the bank honors 1.1705, execute the forward immediately. When the bank reprices the forward to market parity (~1.1073), sign the requoted Forward Contract as our sole hedge** (retaining the money-market hedge strictly as an execution backstop if the bank's forward spread is uncompetitive).

1. **Covered Interest Parity Audit:** Under standard no-arbitrage pricing (actual/360 convention), the theoretical forward rate implied by the 1.0990 spot rate, 4.51% USD rate, and 3.00% EUR rate is **1.1073 USD/EUR** (1.107264), equating to **$14,948,068.08** on €13.5M. The bank's indicative quote of **1.1705** ($15,801,750.00) sits **+0.0632 USD/EUR (+632.4 pips, or +5.71%)** above parity—a **$853,681.92** valuation discrepancy that far exceeds our ±$5,000.00 parity tolerance threshold.
2. **Root Cause of the Discrepancy:** While live EUR/USD spot declined from 1.1221 to 1.0990, the bank's indicative forward quote remained static at 1.1705. In institutional FX markets, a +632-pip deviation from Covered Interest Parity reflects a stale indicative quote rather than an executable arbitrage opportunity.
3. **Why We Sign the Requoted Forward Over the Money-Market Hedge and Put Option:**
   - **Forward vs. Money-Market Hedge (~1.1073):** Once the bank requotes near 1.1073, both instruments lock in virtually identical dollar proceeds (~$14,948,068). Between the two, **the Forward Contract is the superior choice** because it settles off-balance-sheet in a single bilateral transaction with zero upfront cash outlay. Executing the synthetic money-market hedge would require drawing **€13,298,308.98** against revolving euro credit facilities, executing a spot FX conversion, and managing a **$14,614,841.57** USD deposit—consuming valuable credit capacity, grossing up balance-sheet liabilities, and introducing multi-leg operational friction. We should execute the money-market hedge only if the bank's requoted forward carries an execution spread worse than parity by more than $5,000.
   - **Forward vs. Purchased Put Option:** Even if the CFO holds a constructive view on the euro, the put option gives up **$379,439.55** in guaranteed downside protection ($14,568,628.53 net floor vs. $14,948,068.08 forward lock) and requires EUR/USD to climb past **1.1271** (+2.56% from spot) just to match the forward's payout. A commercial merchandiser should not pay $261,900.00 upfront to speculate on a >2.5% currency rally.

---

## E. Executive Justification: Cost, Optionality, and Governance

Selecting the requoted Forward Contract aligns treasury execution with the core economics of physical agricultural merchandising across four executive dimensions:

1. **Weighing Optionality Against Certainty Cost:** A purchased put option is an insurance policy whose value depends on whether spot volatility exceeds the option's implied cost. Here, acquiring upside optionality costs **$261,900.00 in immediate liquidity** ($267,871.47 at maturity) and lowers our worst-case realization by **$379,439.55** relative to a CIP-aligned forward. Unless EUR/USD rises above **1.1271** at settlement, paying for optionality destroys realized margin compared to locking in 1.1073 today. Because our commercial profit is earned on physical soybean basis and crush spread—not foreign exchange speculation—paying an upfront premium for currency upside is misaligned with our business model.
2. **Rejection of Yield-Enhancement Overlays (Written Call):** Selling a call option generates $399,600.00 upfront ($408,711.10 at maturity) and looks attractive in a flat market ($15,245,211.10), but it violates fundamental risk governance. A written call is not a hedge; it caps upside while leaving the firm exposed to unlimited downside losses if the euro weakens below 1.0687. Treasury policy should never trade away tail-risk protection for modest premium income.
3. **Balance-Sheet Efficiency and Liquidity Preservation:** Locking in a forward contract requires zero upfront cash outflow—preserving $261,900.00 in working capital compared to the put option—and avoids the €13.30M credit-facility draw required by a synthetic money-market hedge. Maintaining clean credit availability ensures liquidity remains dedicated to physical grain procurement and margining needs.
4. **Execution Discipline and Controls:** Requiring a live bank requote before trade execution prevents acting on stale indicative pricing while establishing an objective benchmark (**1.1073 USD/EUR**). If the bank's live desk quotes within normal institutional spread of 1.1073, treasury executes the forward immediately; if the desk quotes wide of parity, our verified money-market pipeline provides an immediate, self-executed pricing ceiling.
