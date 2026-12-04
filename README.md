# Awesome Crypto Indices [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of crypto market indices, benchmarks, index tokens, market-cycle indicators, data sources, and tools for building your own crypto index.

Maintained by [CryptoIndex.ai](https://cryptoindex.ai), an independent crypto index research platform. Contributions welcome, see [Contributing](#contributing).

## Contents

- [Broad market benchmarks](#broad-market-benchmarks)
- [Large-cap and blue-chip indices](#large-cap-and-blue-chip-indices)
- [Sector indices](#sector-indices)
- [Tokenized stock indices](#tokenized-stock-indices)
- [Onchain index tokens](#onchain-index-tokens)
- [Market-cycle indicators](#market-cycle-indicators)
- [Index providers](#index-providers)
- [Data sources and APIs](#data-sources-and-apis)
- [Open datasets](#open-datasets)
- [Build and backtest your own index](#build-and-backtest-your-own-index)
- [Learn: methodology and research](#learn-methodology-and-research)

## Broad market benchmarks

- [CI100](https://cryptoindex.ai/analysis/ci-100): 100 leading crypto assets with multi-factor weighting, excluding stablecoins. Has a [free JSON API](https://cryptoindex.ai/api).
- [CMC 100](https://cryptoindex.ai/analysis/cmc100): CoinMarketCap's top-100 cap-weighted index.
- [CCi30](https://cryptoindex.ai/analysis/cci30): rules-based index of the 30 largest cryptocurrencies, rebalanced monthly. Base 100 on 1 January 2015.
- [Coinbase 50](https://cryptoindex.ai/analysis/coinbase-50): Coinbase and MarketVector index of the 50 largest assets listed on Coinbase, rebalanced quarterly.
- [CF Broad Cap](https://cryptoindex.ai/analysis/cf-broad-cap): CF Benchmarks broad-market index.
- [Nasdaq Crypto Index (NCI)](https://cryptoindex.ai/analysis/nasdaq-nci): Nasdaq benchmark calculated by CF Benchmarks, rebalanced quarterly.

## Large-cap and blue-chip indices

- [CI10 Blue Chip](https://cryptoindex.ai/analysis/ci-10): equal-weighted top 10 by market cap, excluding stablecoins.
- [CI25 Large Market](https://cryptoindex.ai/analysis/ci-25): cap-weighted top 25.
- [CMC 20](https://cryptoindex.ai/analysis/cmc20): CoinMarketCap top-20 index.
- [Bitwise 10](https://cryptoindex.ai/analysis/bitwise10): Bitwise 10 Large Cap Crypto Index, tracked by the BITW fund.
- [21Shares HODL basket](https://cryptoindex.ai/analysis/hodl-basket): 21Shares Crypto Basket Index ETP.
- [SIX CMI10](https://cryptoindex.ai/analysis/six-cmi10): SIX Crypto Market Index 10, base 1000 on 30 December 2016.
- [Galaxy Large Cap](https://cryptoindex.ai/analysis/galaxy-large-cap): large-cap benchmark in the style of the Bloomberg Galaxy Crypto Index.

## Sector indices

- [CI AI](https://cryptoindex.ai/analysis/ci-ai): artificial-intelligence crypto assets.
- [CI DePIN](https://cryptoindex.ai/analysis/ci-depin): decentralized physical infrastructure networks.
- [CI RWA](https://cryptoindex.ai/analysis/ci-rwa): real-world asset tokens, equal-weighted.
- [CI DeFi](https://cryptoindex.ai/analysis/ci-defi): top 10 DeFi tokens, equal-weighted.
- [SoSoValue DeFi](https://cryptoindex.ai/analysis/sosovalue-defi): SoSoValue's DeFi sector index.
- [CI Solana](https://cryptoindex.ai/analysis/ci-solana): Solana ecosystem.
- [CI Base](https://cryptoindex.ai/analysis/ci-base): Base ecosystem.
- [CI Perp DEX](https://cryptoindex.ai/analysis/ci-perp-dex): perpetual decentralized exchanges.
- [CI Prediction Markets](https://cryptoindex.ai/analysis/ci-prediction): prediction-market protocols.
- [CI Gaming](https://cryptoindex.ai/analysis/ci-gaming): gaming and GameFi tokens.
- [CI Privacy](https://cryptoindex.ai/analysis/ci-privacy): privacy coins.
- [Layer 1 index](https://cryptoindex.ai/analysis/layer1-index): equal-weighted Layer 1 networks excluding BTC and ETH.
- [Meme index](https://cryptoindex.ai/analysis/meme-index): largest meme tokens.

## Tokenized stock indices

- [CI Stocks](https://cryptoindex.ai/analysis/ci-stocks): tokenized equities, equal-weighted.
- [CI BStocks](https://cryptoindex.ai/analysis/ci-bstocks): Base Stocks (bStocks) tokenized equities.
- [CI Pre-IPO](https://cryptoindex.ai/analysis/ci-preipo): tokenized pre-IPO and private-market exposure.

## Onchain index tokens

ERC-20 tokens backed by a basket of other tokens. You can buy them, hold them, and usually redeem them for the underlying assets.

- [Reserve Protocol Index DTFs](https://app.reserve.org): onchain index funds on Ethereum, Base, and BSC, including CF Large Cap (LCAP), CoinMarketCap 20 (CMC20), and the Bloomberg Galaxy Crypto Index (BGCI). [Open API and SDK](https://www.npmjs.com/package/@reserve-protocol/dtf-sdk).
- [SoSoValue SSI](https://sosovalue.com): index tokens such as MAG7.ssi, DEFI.ssi, and MEME.ssi.
- [Index Coop](https://indexcoop.com): DeFi Pulse Index (DPI), Metaverse Index (MVI), and leveraged index tokens.

## Market-cycle indicators

- [Altcoin Season Index](https://cryptoindex.ai/altseason): the share of large altcoins that outperformed Bitcoin over 90 days, on a 0–100 scale.
- [Crypto Fear and Greed Index](https://cryptoindex.ai/fear-greed): a daily market sentiment score with full history.
- [Bitcoin Dominance](https://cryptoindex.ai/dominance): Bitcoin's share of total crypto market cap, plus stablecoin and RWA share.
- [Alternative.me Fear and Greed](https://alternative.me/crypto/fear-and-greed-index/): the original Fear and Greed data source.
- [Blockchaincenter Altcoin Season](https://www.blockchaincenter.net/en/altcoin-season-index/): long-history Altcoin Season Index.

## Index providers

- [CF Benchmarks](https://www.cfbenchmarks.com): regulated benchmark administrator behind the Nasdaq Crypto Index, CF Broad Cap, and CF Large Cap.
- [MarketVector](https://www.marketvector.com): digital-asset indices, including the Coinbase 50.
- [CoinDesk Indices](https://www.coindesk.com/indices): CoinDesk 20 and sector indices.
- [CCi30](https://cci30.com): independent top-30 crypto index.
- [CoinMarketCap Indices](https://coinmarketcap.com): CMC 20 and CMC 100.
- [Bitwise](https://bitwiseinvestments.com): Bitwise 10 index and funds.
- [SIX](https://www.six-group.com): SIX Crypto Market Indices.

## Data sources and APIs

- [CryptoIndex.ai API](https://cryptoindex.ai/api): free JSON API for the CI100 benchmark.
- [CoinGecko API](https://docs.coingecko.com): prices, market caps, and coin categories.
- [CoinMarketCap API](https://coinmarketcap.com/api/): prices, market caps, and global metrics.
- [DefiLlama](https://defillama.com): TVL, stablecoins, and DeFi data.
- [Reserve DTF SDK](https://www.npmjs.com/package/@reserve-protocol/dtf-sdk): onchain index token compositions and prices.

## Open datasets

- [Crypto index vs Bitcoin, 2018–2026](https://cryptoindex.ai/data/index-vs-bitcoin-2018-2026.csv): yearly returns of Bitcoin, the Bitwise 10 index, and BITW NAV.
- [Tech sell-offs vs Bitcoin, 2022–2026](https://cryptoindex.ai/data/tech-selloffs-vs-bitcoin-2022-2026.csv): Bitcoin returns during major tech-stock sell-offs.

## Build and backtest your own index

- [Cryptoindex Pro](https://cryptoindex.pro): build a custom crypto basket, backtest it against BTC or a benchmark, share it, and apply it on an exchange with a trade-only API key.
- [Discover community indices](https://cryptoindex.pro/discover): public baskets built by Cryptoindex Pro users.
- [How Cryptoindex Pro works](https://cryptoindex.pro/how-it-works): weighting modes, rebalancing, and backtest assumptions.

## Learn: methodology and research

- [CryptoIndex benchmarks](https://github.com/cryptoindex-ai/crypto-index-benchmarks): the CI benchmark family and market indicators.
- [CryptoIndex methodology](https://cryptoindex.ai/methodology): general principles of index construction, weighting, and rebalancing.
- [What is a crypto index?](https://cryptoindex.ai/guides/what-is-a-crypto-index): how indices are calculated, weighted, and rebalanced.
- [How to build a custom crypto index fund](https://cryptoindex.ai/guides/how-to-build-a-custom-crypto-index-fund)
- [Crypto index rebalancing](https://cryptoindex.ai/guides/crypto-index-rebalancing)
- [Crypto sector indices](https://cryptoindex.ai/guides/crypto-sector-indices)
- [Crypto index comparison](https://cryptoindex.ai/guides/crypto-index-comparison)
- [Crypto Index Benchmark Report 2026](https://cryptoindex.ai/research/crypto-index-benchmark-report-2026): eight benchmarks compared on universe, weighting, concentration, and investability.
- [The State of Crypto Indices 2026](https://cryptoindex.ai/research/state-of-crypto-indices-2026): fees, concentration in BTC and ETH, and closed products.
- [Do crypto index funds beat Bitcoin?](https://cryptoindex.ai/research/do-crypto-index-funds-beat-bitcoin)
- [Cap-weighted vs equal-weighted](https://cryptoindex.ai/blog/cap-weighted-vs-equal-weighted)
- [Your ten-asset crypto index is mostly two assets](https://cryptoindex.ai/blog/your-ten-asset-crypto-index-is-mostly-two-assets)

## Contributing

Pull requests are welcome. Please:

- add one item per line, in the format `[Name](link): short description.`
- link to the primary source or a page with a live value and methodology
- avoid paid promotion, referral links, and dead products

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright to this list.
