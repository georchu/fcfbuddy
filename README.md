<script type="text/javascript" async
  src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/MathJax.js?config=TeX-MML-AM_CHTML">
</script>

# FCFBuddy 📈

> **Institutional-Grade Financial Valuation, Right in Your Pocket.**
> A local-first, privacy-preserving Free Cash Flow (FCF) and Discounted Cash Flow (DCF) modeling application for iOS.

---

## 🌟 Overview

**FCFBuddy** is designed for value investors, equity research analysts, and finance professionals who demand rigorous, data-driven stock valuations without compromising data privacy. 

Built with a **local-first philosophy**, FCFBuddy processes all complex valuation algorithms and interactive models directly on your device. Your custom assumptions, portfolio tickers, and target intrinsic values never touch an external server. 

---

## ✨ Key Features

*   **Rapid DCF Modeling:** Project multi-year Free Cash Flow projections instantly by adjusting revenue growth, operating margins, and discount factors.
*   **Dynamic Margin of Safety:** Instantly visualize the variance between the market's current stock price and your calculated intrinsic value to protect your capital.
*   **Granular Yearly Breakdown:** Access a comprehensive, interactive present value (PV) breakdown table, explicitly breaking down discrete forecast years and Terminal Value (TV).
*   **Premium Customizations:** Tailor terminal valuation logic using either the Perpetual Growth Model or Terminal Multiple approaches.
*   **Dark Gold Premium UI:** A beautifully optimized, high-contrast dark theme designed for deep-dive financial analysis sessions.

---

## 🔬 Valuation Methodology & Formulas

FCFBuddy relies on standard, rigorous corporate finance valuation frameworks to calculate the **Intrinsic Value per Share**.

### 1. Present Value of Free Cash Flow ($PV_{FCF}$)
For each explicit forecast year $t$, the Free Cash Flow is discounted back to the present using the Weighted Average Cost of Capital ($WACC$):

$$PV_{FCF} = \sum_{t=1}^{n} \frac{FCF_t}{(1 + WACC)^t}$$

### 2. Terminal Value ($TV$)
To capture the value of the business beyond the explicit forecast period, FCFBuddy utilizes the **Gordon Growth Model**:

$$Terminal\ Value\ (TV) = \frac{FCF_n \times (1 + g_{terminal})}{WACC - g_{terminal}}$$

*Where $g_{terminal}$ represents the perpetual terminal growth rate.*

The Terminal Value is then discounted back to present value and aggregated with the explicit cash flows to derive the total **Enterprise Value (EV)**.

---

## 🔒 Privacy & Data Sovereignty

*   **No Data Collection:** FCFBuddy does not track, log, or upload your inputs, stock selections, or intrinsic value targets.
*   **Local Processing:** 100% of the mathematical matrix operations and DCF structures run natively on iOS client-side architecture.
*   **Secure Subscriptions:** In-app premium purchases are validated securely via Apple's native environment leveraging anonymized receipt tokens.

---

## 📜 Legal & Documentation

For App Store compliance and user transparency, you can access our official legal links below:
*   [Privacy Policy](privacy.html)
*   [Terms of Service & EULA](terms.html)

---

## 📋 Disclaimer

FCFBuddy is a financial analysis and valuation calculator intended for informational and educational purposes only. FCFBuddy DOES NOT provide financial, investment, legal, or tax advice. Past performance is not indicative of future results. All investment decisions carry risk, and users are solely responsible for their own empirical research and market outcomes.

***

*Developed with precision for the modern value investor.*
