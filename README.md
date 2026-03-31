

# 🏏 Cricket Prediction Market (LMSR-Based)

This decentralized contract enables participants to trade outcome-based tokens on cricket matches. The underlying mechanism is powered by the **Logarithmic Market Scoring Rule (LMSR)**, a mathematical framework designed to ensure continuous liquidity and dynamic price adjustment in prediction markets.

---

## 🔹 Market Mechanism: LMSR

The LMSR defines both the **cost function** (how much traders must pay to acquire shares) and the **price function** (the implied probability of each outcome).  

### 1. **Cost Function**

The total cost of holding a portfolio of shares is:

$$C(q_{yes}, q_{no}) = b \cdot \ln \left( e^{\frac{q_{yes}}{b}} + e^{\frac{q_{no}}{b}} \right)$$

Where:
- \( b \) = liquidity parameter (controls market depth and sensitivity to trades)  
- \( q_{yes} \) = outstanding YES shares  
- \( q_{no} \) = outstanding NO shares  

This function ensures that the market maker can always quote prices and that the cost of buying additional shares grows logarithmically with demand.

---

### 2. **Price Functions**

The instantaneous price of each outcome is derived from the gradient of the cost function:

- **YES Price:**
$$P_{yes} = \frac{e^{\frac{q_{yes}}{b}}}{e^{\frac{q_{yes}}{b}} + e^{\frac{q_{no}}{b}}}$$

- **NO Price:**
$$P_{no} = 1 - P_{yes}$$

These prices represent the market’s consensus probability for each outcome.

---

## 🔹 Example Scenario: *“Will India win the 2025 Champions Trophy?”*

Let’s walk through a trading sequence:

### Initial Market State
```bash
b = 1000                # Liquidity parameter
q_yes = 100,000         # Initial YES shares
q_no = 100,000          # Initial NO shares
```

1. **Initial Prices:**
$$P_{yes} = \frac{e^{100}}{e^{100} + e^{100}} = 0.5$$

- Market probability: **50% YES / 50% NO**  
- Both outcomes start equally likely.

---

2. **Trader buys 50,000 YES shares:**
```bash
New q_yes = 150,000
```

$$P_{yes} = \frac{e^{150}}{e^{150} + e^{100}} \approx 0.73$$

- Market probability shifts to **73% YES**.  
- Reflects increased confidence in India winning.

---

3. **Another trader buys 75,000 NO shares:**
```bash
New q_no = 175,000
```

$$P_{yes} = \frac{e^{150}}{e^{150} + e^{175}} \approx 0.31$$

- Market probability shifts to **31% YES**.  
- Reflects stronger demand for NO shares.

---

## 🔹 Practical Workflow

1. **Trading**
   - Buy **YES tokens** if you believe India will win.  
   - Buy **NO tokens** if you believe India will lose.  
   - Prices adjust automatically after each trade, reflecting updated probabilities.

2. **Settlement**
   - At event conclusion:  
     - Winning tokens = **1 USDC**  
     - Losing tokens = **0 USDC**

3. **Example Trade**
   - Current YES price = **0.5 USDC**  
   - Buy **1000 YES tokens**  
   - Approximate cost = **500 USDC** (plus slippage from LMSR curve)  
   - If India wins → Receive **1000 USDC**  
   - If India loses → Receive **0 USDC**

---

## 🔹 Key Technical Insights

- **Liquidity Parameter \( b \):**  
  - Higher \( b \) → smoother price changes, deeper liquidity.  
  - Lower \( b \) → sharper price swings, more volatile market.

- **Continuous Market Maker:**  
  - LMSR ensures prices are always available.  
  - No need for counterparties; the contract itself provides liquidity.

- **Probabilistic Interpretation:**  
  - Prices directly map to implied probabilities.  
  - Traders collectively “vote” with capital, creating a crowd-sourced forecast.

---

✨ This structure makes the market self-adjusting, transparent, and mathematically fair, while allowing cricket fans to speculate on match outcomes with clear, probability-based pricing.  

