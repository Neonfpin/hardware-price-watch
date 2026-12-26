# Hardware Price Watch

Daily tracking of PC hardware prices in China, by [@Neonfpin](https://github.com/Neonfpin).

## Watchlist

- **GPU:** RTX 5060 8G, RTX 5060 Ti 16G, RTX 4060 8G (any brand)
- **SSD:** 1TB / 2TB from Zhitai (致态), Samsung, Western Digital, Acer
- **Memory:** DDR4 32G, DDR5 32G (2×16)
- **Platforms watched:** Pinduoduo, Douyin, Taobao, Xianyu (second-hand)

## Latest snapshot (2026-12-26)

| Item | Price (CNY) | Note |
|---|---|---|
| RTX 5060 8G | from ¥3,330 | channel reference, flat (diannaobaojia 2026-12-25; range ¥3,330–3,730) |
| RTX 5060 Ti 16G | ¥5,700–6,049 | channel reference, flat (diannaobaojia 2026-12-25; excl. one ¥7,950 outlier) |
| RTX 4060 8G | ¥2,740 channel (carried) / ¥2,390 Xianyu median asking (carried) | refurbished-channel ¥2,439 flat (diannaobaojia 2026-12-25; no new-channel entry); h3xsearch updated 2026-12-25 has no 4060 median; second-hand asking ≠ sold price |
| RTX 5060 (Xianyu) | ¥3,100 median asking | flat; h3xsearch updated 2026-12-25, Dec cumulative n=117; asking ≠ sold price |
| SSD 1TB | ~¥625 (PCIe 4.0) | up ¥20 vs carried ¥605; Hupu 2026-12-25 post |
| SSD 2TB | ~¥1,359 (PCIe 4.0) | flat; Hupu 2026-12-25 post |
| DDR5 32G | from ¥1,399 | third-tier domestic kits, data to 2026-12-04; Hupu 2026-12-25 16GB×2 ¥1,900, up ¥51 vs last ¥1,849 |
| DDR4 32G | ~¥718 | carried flat; Hupu 2026-12-25 index only (¥21.44/GB), no 16GB×2 figure |

## Price trend

![Price trend](assets/price-trend.png)

## Data

Daily records live in [`data/prices.csv`](data/prices.csv), starting 2026-12-04.

## Methodology & honesty notes

- Platform product pages (Pinduoduo / Taobao / Douyin / Xianyu) are behind login walls for automated checks, so most figures are **channel / market-summary reference prices**, not checkout prices. Each row in the CSV records its source caliber.
- Channel GPU prices are untaxed wholesale references.
- Xianyu figures are median **asking** prices, not transaction prices.
- Nothing here is a purchase recommendation; always confirm the final price in the app before buying.
