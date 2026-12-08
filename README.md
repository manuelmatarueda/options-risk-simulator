# 📈 Options Risk Simulator

**A visual, zero-backend Black-Scholes options laboratory & strategy payoff simulator built to run 100% in your browser.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Simulator-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://manuelmatarueda.github.io/options-risk-simulator/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](./LICENSE)
[![Zero Backend](https://img.shields.io/badge/Backend-None_(100%25_Client--Side)-38bdf8?style=for-the-badge)](#)
[![100% AI-Generated](https://img.shields.io/badge/Code-100%25_AI--Generated-a855f7?style=for-the-badge)](#)

---

## ✨ Overview

**Options Risk Simulator** is an interactive analytical tool for options traders who look beyond static expiration diagrams. Model multi-expiration structures, shape realistic **2D Implied Volatility Skew & Term Structure** surfaces, scrub forward day by day or minute by minute through intraday **Theta decay (`T+x`)**, and simulate trade adjustments with realistic order locking (`Draft → Open → Close` and `-1` / `+1` partial scaling) — all locally on your machine with **zero servers, zero accounts, and zero tracking**.

---

## 🚀 Key Features

* **2D Volatility Surface (`IV Skew` & Term Structure):**
  * Configure quadratic volatility curves across strikes (`IV(x, T) = a·x² + b·x + c + d·ΔT`) with built-in presets (**Flat BS**, **Index Skew**, **Calendar Event**, and **Symmetric Smile**).
  * Automatically scales skew across expirations via $\sqrt{T_{\text{ref}}/T}$ and keeps `T+x` curves invariant when shifting the underlying spot price.
* **Intraday `T+x` & Calendar Decay:**
  * Scrub forward by calendar days (**Date Slider**) or minute by minute within customizable market open/close hours (**Time Slider**) to observe live time decay and convergence toward expiration.
* **Multi-Expiration & Multi-Asset Strategies:**
  * Mix **Calls**, **Puts**, **Stocks**, and **Futures** with independent expiration dates and times inside a single position card to simulate **Calendars**, **Diagonals**, **LEAPS**, and dynamic delta hedges.
* **Realistic Order Lifecycle (`Draft → Open → Close` & Scale Out):**
  * **Draft:** Build legs with live Black-Scholes theoretical pricing synced automatically as you adjust strikes, expirations, or volatility.
  * **Open:** Lock entry specs (`Strike`, `Qty`, `Expiration`, `Entry Price`) so subsequent Spot, Time, and Volatility changes reflect true **Unrealized P&L**.
  * **Partial & Full Close (`-1` / `+1` / `Close`):** Scale out of multi-contract legs one contract at a time (`-1`), revert over-closed units (`+1`), or close the full leg (`Close`) to separate **Realized P&L** from **Unrealized P&L**.
* **Multi-Strategy Overlay:**
  * Create multiple color-coded position cards to compare alternative structures or adjustments side by side on an interactive Plotly chart with `±15%` / `±30%` / `±50%` quick zooms, **Fit Strikes**, and downward full-height expansion.
* **100% Client-Side & Portable JSON:**
  * Export entire workspaces (including volatility surface parameters and all open/closed legs) to local `.json` files and reload them anytime.

---

## 📸 Screenshots

| Multi-Strategy Overlay & `T+x` Decay | Calendar & Multi-Expiration Modeling |
| :---: | :---: |
| ![Multi-Strategy Overlay](./img/slide-1.png) | ![Calendar Spreads](./img/slide-2.png) |

| Low Volatility Profile | High Volatility Profile |
| :---: | :---: |
| ![Low Volatility](./img/slide-3.png) | ![High Volatility](./img/slide-4.png) |

| Adjustmens | Clone and modify your positions |
| :---: | :---: |
| ![Low Volatility](./img/slide-5.png) | ![High Volatility](./img/slide-6.png) |

| JSON export/import support | IV Skew editor |
| :---: | :---: |
| ![Low Volatility](./img/slide-7.png) | ![High Volatility](./img/slide-8.png) |

| Stocks and Futures support | 0DTE and last day T+x behaviour |
| :---: | :---: |
| ![Low Volatility](./img/slide-9.png) | ![High Volatility](./img/slide-10.png) |

| Partial closing on multiple contracts per leg | Give it a try |
| :---: | :---: |
| ![Low Volatility](./img/slide-11.png) | ![High Volatility](./img/slide-12.png) |

---

## 🛠️ Quick Start Guide

1. **Open the Simulator:** Launch the [Live Web App](https://manuelmatarueda.github.io/options-risk-simulator/) or open `simulator.html` directly in any modern browser.
2. **Build a Strategy:**
   * Click **`+ Add Position`** to create a strategy card and **`+ Add Leg`** to add Calls, Puts, Stocks, or Futures.
   * While a leg is in **`Draft`**, changing its Strike, Expiration, or the **2D IV Skew** surface automatically updates its theoretical Black-Scholes entry price.
   * Click **`Open`** on each leg to lock in your execution specs.
3. **Simulate Time, Spot & Volatility:**
   * Move the **Underlying Price** (`-50`, `-5`, `-.5`, `+.5`, `+5`, `+50`), **Date Slider**, **Time Slider**, or **ATM Volatility** to see real-time **Unrealized P&L** and the dashed **`T+x`** curve evolve.
   * To simulate an adjustment or scale out of a position, use **`-1`** on multi-contract legs to close 1 contract at a time (or **`+1`** on the closed row to undo a partial close), or click **`Close`** to liquidate the entire leg and lock in **Realized P&L**.
4. **Save & Share Scenarios (JSON):**
   * Click **`Export JSON`** in the top bar to download your scenario as a `.json` file, and **`Import JSON`** to restore it later.

---

## 📂 Repository Structure

```text
options-risk-simulator/
├── index.html       # Project landing page with interactive showcase carousel
├── simulator.html   # Self-contained Black-Scholes Options Risk Simulator app
├── img/             # Showcase screenshots (slide-1.png .. slide-12.png)
├── LICENSE          # MIT License
└── README.md        # Project overview & quick guide
```

---

## 🤖 Transparency & Engineering Note

This project was built through human-guided AI engineering — **100% of the HTML, CSS, and JavaScript code was generated with AI** under the functional design, quantitative validation, and iterative direction of **Manuel Mata Rueda**.

---

## ⚠️ Disclaimer & License

* **Educational Use Only:** Theoretical Black-Scholes projections and P&L curves are mathematical approximations and do **not** account for commissions, bid-ask spreads, slippage, dividends, or early assignment. Nothing in this repository constitutes financial or investment advice. Use at your own risk.
* **License:** Released under the [MIT License](./LICENSE) &copy; 2026 Manuel Mata Rueda.
