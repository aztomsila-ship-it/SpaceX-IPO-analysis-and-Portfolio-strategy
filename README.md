# Trading the SpaceX IPO (May–June 2026)

Event-driven market research, cross-asset portfolio construction, quantitative risk analysis, and tactical trade execution around SpaceX’s June 2026 NASDAQ listing.

## Overview
Following SpaceX’s May 20, 2026 S-1 filing (targeting up to $75B in proceeds at a ~$1.8T valuation), this project maps the IPO’s cross-asset ripple effects, translates the thesis into a two-track positioning strategy, and documents a defined-risk listing trade.

## Strategy Architecture

### 1. Tactical Track: Listing-Day Scalp
* **Approach:** High-volatility event scalp with a hard 2% account-risk cap and predefined exit targets.
* **Execution:** Opened at $166 and closed 3 days later at $182 (+9.6% underlying move; ~48% return on margin at 5x leverage before fees and funding costs).

### 2. Thematic Track: Long-Term Cross-Asset Basket
* **Long Alphabet (GOOGL — 25%):** Lower-volatility upside exposure via early equity stake and multi-year cloud/storage infrastructure ties.
* **Short Tesla (TSLA — 12.5%):** Capital-rotation thesis based on historical founder-second-act dislocations (e.g., Microsoft/1998, Tesla/Rivian, Twitter acquisition).
* **Long EchoStar (SATS — 12.5%):** Satellite-communications proxy (selected over LG Energy).
* **Long Gold (XAU — 25%):** Uncorrelated ballast and hedge against mega-IPO melt-up risk.

## Quantitative Risk Check (MATLAB)
Ran a Principal Component Analysis (PCA) via Singular Value Decomposition (SVD) across the basket (Gold, Tesla, EchoStar, and LG Energy) using June 1 and June 10 snapshots to inspect factor concentration:
* **Key Finding:** Gold dominated PC1 (loading: `-0.9766`), driving the majority of basket movement in the window, while EchoStar carried a smaller PC1 weight (`-0.0438`) than LG Energy (`-0.1803`).
* **Methodological Note:** With two snapshots (1 degree of freedom), PC1 captures 100% of variance by construction; the analysis serves as a directional loadings check rather than a full-series diversification proof.

## Tools & Concepts
* **Quantitative Analysis:** MATLAB (PCA / SVD)
* **Financial Domains:** Event-Driven Trading, Cross-Asset Strategy, Risk Management, IPO Market Microstructure
```[cite: 3]

<FollowUp label="Want me to also write a 2-bullet resume entry for this project?" query="Yes, write a concise 2-bullet resume entry for this SpaceX IPO project tailored for quant trading roles."/>
