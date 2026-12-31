# Hardware Price Watch

Daily tracking of PC hardware prices in China, by [@Neonfpin](https://github.com/Neonfpin).

## Watchlist

- **GPU:** RTX 5060 8G, RTX 5060 Ti 16G, RTX 4060 8G (any brand)
- **SSD:** 1TB / 2TB from Zhitai (致态), Samsung, Western Digital, Acer
- **Memory:** DDR4 32G, DDR5 32G (2×16)
- **Platforms watched:** Pinduoduo, Douyin, Taobao, Xianyu (second-hand)

## Latest snapshot (2026-12-31)

| Item | Price (CNY) | Note |
|---|---|---|
| RTX 5060 8G | from ¥3,330 | channel reference, flat (diannaobaojia 2026-12-30; range ¥3,330–3,730) |
| RTX 5060 Ti 16G | ¥5,700–5,950 | channel reference, low flat, upper down vs ¥6,049 (diannaobaojia 2026-12-30) |
| RTX 4060 8G | ¥2,740 channel (carried) / ¥2,390 Xianyu median asking (carried) | refurbished-channel ¥2,459 new MSI entry (diannaobaojia 2026-12-30; no new-channel entry); h3xsearch updated 2026-12-30 has no 4060 median; second-hand asking ≠ sold price |
| RTX 5060 (Xianyu) | ¥3,135 median asking | flat; h3xsearch updated 2026-12-30, Dec cumulative n=136; asking ≠ sold price |
| SSD 1TB | ~¥625 (PCIe 4.0) | carried flat; no Hupu 2026-12-30 figure found, last Hupu 2026-12-25 |
| SSD 2TB | ~¥1,359 (PCIe 4.0) | carried flat; last Hupu 2026-12-25 |
| DDR5 32G | from ¥1,399 | third-tier domestic kits, data to 2026-12-04; Hupu 2026-12-25 16GB×2 ¥1,900 last figure |
| DDR4 32G | ~¥718 | carried flat; no new Hupu text figure 2026-12-30 |

## Price trend

![Price trend](assets/price-trend.png)

## Data

Daily records live in [`data/prices.csv`](data/prices.csv), starting 2026-12-04.

## Methodology & honesty notes

- Platform product pages (Pinduoduo / Taobao / Douyin / Xianyu) are behind login walls for automated checks, so most figures are **channel / market-summary reference prices**, not checkout prices. Each row in the CSV records its source caliber.
- Channel GPU prices are untaxed wholesale references.
- Xianyu figures are median **asking** prices, not transaction prices.
- Nothing here is a purchase recommendation; always confirm the final price in the app before buying.
