Suppose a hedge fund spots a mispricing in the 10-year US Treasury market:
- **Spot (Cash) Treasury Bond Price:** $99.50
- **Treasury Futures Contract Price:** $100.00
- **The "Basis" (Spread):** $0.50 per $100 face value (or 50 basis points).

**Step 1: Enter the Trade (Day 1)**
- The fund buys **$100 million** worth of the physical 10-year Treasury bond at **$99.50** (costing $99.5 million).
- Instead of using its own cash, the fund pledges those bonds in the overnight **repo market** to borrow **$99.5 million** (often putting down only 1%–2% of its own capital as a "haircut").
- Simultaneously, the fund sells **$100 million** worth of Treasury futures at **$100.00**, locking in that selling price for a future delivery date (say, 3 months out).

**Step 2: Hold and Finance (Months 1 to 3)**
- Over the next three months, the fund earns the coupon interest on the physical Treasury bond it holds.
- At the same time, it pays daily interest on its $99.5 million repo loan.

**Step 3: Convergence and Exit (Expiration Date)**
- At expiration, the futures price and cash bond price converge (suppose both are now at **$99.80**).
- The fund delivers the physical bonds to fulfill the futures contract at the locked-in price of **$100.00**, uses the proceeds to pay off the **$99.5 million** repo loan, and keeps the **$0.50** spread (adjusted for the net difference between the bond's coupon earned and the repo interest paid).


---

The **Cash-Futures Basis Trade** is essentially picking up pennies in front of a steamroller. Because the mispricing between a physical government bond and its futures contract is microscopic—often just **0.05% to 0.25%**—putting down $1 million of your own cash would only net you $500 to $2,500 over several months.

  

To make those pennies add up to millions, hedge funds use **massive leverage** (borrowing almost all the money needed for the trade), which magnifies small gains—and turns small market hiccups into existential threats.

  

### Part 1: How 50x to 100x Leverage Works (With an Example)

**Leverage** means using a tiny slice of your own cash (equity) to control a massive financial position by borrowing the rest.

  

- **50x leverage** means for every **$1** of your own money, you control **$50** worth of bonds (98% borrowed).
    
- **100x leverage** means for every **$1** of your own money, you control **$100** worth of bonds (99% borrowed).
    

#### Concrete Example: Unlevered vs. 100x Levered

Imagine a hedge fund spots a **0.20%** (20 basis point) arbitrage profit on a 3-month Treasury basis trade:

  

- **Spot Treasury Bond:** $99.80
    
- **Treasury Futures Contract:** $100.00
    
- **Profit per $100 bond:** $0.20 (0.20%)
    

Now compare two ways of executing this trade:

  

|**Metric**|**Scenario A: No Leverage (1x)**|**Scenario B: 100x Leverage**|
|---|---|---|
|**Hedge Fund's Own Cash**|$1,000,000|$1,000,000|
|**Borrowed via Repo Market**|$0|$99,000,000|
|**Total Position Size**|$1,000,000|$100,000,000|
|**Gross Profit (0.20% spread)**|**$2,000**|**$200,000**|
|**Return on Fund's Own Cash**|**0.20%** (not worth the effort)|**20.0%** in 3 months (~80% annualized)|

In Scenario B, the fund pledges the $100 million of bonds as collateral in the **repo market** to borrow $99 million, putting down just $1 million (a 1% "haircut") of its own capital. A tiny 0.20% price gap suddenly becomes a 20% return on equity.

  

### Part 2: Where the Risk Lies (When the Steamroller Hits)

At 100x leverage, your **$1 million cushion** is only **1%** of your $100 million position. Even though the two legs of the trade (long bond, short futures) cancel each other out at expiration, they are held in **two different places** with different daily cash rules.

  

If market volatility spikes _before_ expiration, three things can break the trade at once:

  

#### 1. Futures Margin Calls (Immediate Cash Drain)

Futures exchanges calculate gains and losses every single day (mark-to-market).

  

- **What happens:** Suppose bad economic news hits, investors rush into safe Treasuries, and bond prices jump by **2%** ($2 million gain on your physical bonds, $2 million loss on your short futures).
    
- **The trap:** Even though you _gained_ $2 million on your physical bonds, that profit is locked up on paper until you sell them. Meanwhile, the futures clearinghouse demands **$2 million in hard cash immediately** to cover your futures loss.
    
- **The wipeout:** You only have $1 million of your own cash in the trade. You are instantly short $1 million and must scramble to raise cash or liquidate.
    

#### 2. Repo Haircut Spikes (Lenders Demand More Collateral)

Repo loans are usually rolled over **every single day** (overnight repo).

  

- **What happens:** During a market panic, repo lenders get nervous about bond price swings and raise the required "haircut" from **1% to 3%**.
    
- **The trap:** To keep financing your $100 million bond pile, you suddenly need **$3 million** of your own cash instead of $1 million. If you don't have an extra $2 million sitting around, the repo lender refuses to roll over your loan.
    

#### 3. Repo Rate Spikes (Negative Carry)

Your profit relies on the bond's interest rate being higher than the daily repo borrowing rate.

  

- **What happens:** If cash becomes scarce in the financial system (like in September 2019 or March 2020), overnight repo rates can suddenly spike from 5% to 8% or 10%.
    
- **The trap:** Borrowing the $99 million now costs _more_ per day than the bond earns, turning a guaranteed profit into a daily cash bleed.
    

### The Domino Effect (Systemic Risk)

When a 100x levered fund gets hit with a margin call or a repo haircut spike it cannot pay, it is forced to **dump its $100 million of physical Treasury bonds** onto the market immediately at whatever price it can get. Because dozens of massive hedge funds run the exact same trade simultaneously, they all rush for the exit at the same time—causing Treasury prices to crash and freezing up the world's most important bond market.