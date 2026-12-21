# Awesome Bitcoin Economics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of research, data and writing on Bitcoin as an economic system: money, payments, fees, saving, the economics of mining and what the public ledger reveals about behavior.

Bitcoin only. No price predictions, trading or investment material. Entries are chosen for what they help a reader understand, not for their conclusions: critical work is as welcome as favorable work. Maintained by [The Economic Node](https://theeconomicnode.com/), an independent research project; our own work is listed in its own section so it is easy to skip.

**Looking for academic papers?** Our [Bitcoin economics research index](https://theeconomicnode.com/research-index/) lists the papers and reports we have read in full, each with notes on what it found, how and on what data. This list does not repeat them: it covers the data, tools, dashboards, books and courses, founding essays, central-bank reports and other work that sits outside the index.

## Contents

- [Start here](#start-here)
- [Money and monetary theory](#money-and-monetary-theory)
- [Mining, fees and payments](#mining-fees-and-payments)
- [Studies of the ledger](#studies-of-the-ledger)
- [Policy and central-bank reports](#policy-and-central-bank-reports)
- [Data and dashboards](#data-and-dashboards)
- [Software](#software)
- [Books and courses](#books-and-courses)
- [Following the research](#following-the-research)
- [From The Economic Node](#from-the-economic-node)
- [Contributing](#contributing)

## Start here

- [Innovations in Payment Technologies and the Emergence of Digital Currencies](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q3/innovations-in-payment-technologies-and-the-emergence-of-digital-currencies) - Ali, Barrdear, Clews and Southgate, Bank of England *Quarterly Bulletin* (2014 Q3). A plain introduction to how Bitcoin combines a new money with a decentralized payment system.
- [Bitcoin's Academic Pedigree](https://queue.acm.org/detail.cfm?id=3136559) - Narayanan and Clark, *ACM Queue* (2017). Where Bitcoin's parts came from in earlier research, and what was new in putting them together.
- [Shelling Out: The Origins of Money](https://nakamotoinstitute.org/library/shelling-out/) - Szabo (2002), Satoshi Nakamoto Institute. Why collectibles became early money, an essay that shaped many Bitcoin designers' ideas of what money is.
- [Money, Blockchains, and Social Scalability](https://nakamotoinstitute.org/library/money-blockchains-and-social-scalability/) - Szabo (2017), Satoshi Nakamoto Institute. Why Bitcoin spends heavily on computation to cut the need for trust between strangers.

## Money and monetary theory

- [Synthetic Commodity Money](https://www.cato.org/sites/cato.org/files/articles/synthetic-commodity-money.pdf) - Selgin, working paper (2013), later in the *Journal of Financial Stability* (2015). Bitcoin as a money that is scarce like a commodity but has no use other than as money, with supply set by rule rather than by an authority.
- [The Economics of Cryptocurrencies: Bitcoin and Beyond](https://www.bankofcanada.ca/2019/09/staff-working-paper-2019-40/) - Chiu and Koeppl, Bank of Canada staff working paper (2019). A general-equilibrium model of how a proof-of-work money must be designed to prevent double-spending, and what it costs compared with ordinary money.
- [Trading and Arbitrage in Cryptocurrency Markets](https://eprints.lse.ac.uk/100409/) - Makarov and Schoar, *Journal of Financial Economics* (2020). Why bitcoin prices differed across countries for weeks in 2017-2018, and what that shows about capital controls.
- [Crypto Trading and Bitcoin Prices: Evidence from a New Database of Retail Adoption](https://www.bis.org/publ/work1049.htm) - Auer, Cornelli, Doerr, Frost and Gambacorta, BIS working paper (2022). Daily use of retail trading apps in 95 countries, showing new users arrive as the price rises.
- [Bit Gold](https://nakamotoinstitute.org/library/bit-gold/) - Szabo (2005), Satoshi Nakamoto Institute. A proposal for unforgeably costly digital money, the closest design precursor to Bitcoin.
- [Economics of Bitcoin: Is Bitcoin an Alternative to Fiat Currencies and Gold?](https://nakamotoinstitute.org/library/economics-of-bitcoin/) - Šurda, master's thesis (2012), Satoshi Nakamoto Institute. An early economic analysis of whether bitcoin can compete with state money and gold.
- [The Market for Cryptocurrencies](https://www.mercatus.org/hayekprogram/research/journal-articles/market-cryptocurrencies) - White, *Cato Journal* (2015). Why bitcoin gained value through a fixed, publicly recorded supply rather than the redeemability economists expected of private money.
- [Bitcoin Will Bite the Dust](https://www.cato.org/cato-journal/springsummer-2015/bitcoin-will-bite-dust) - Dowd and Hutchinson, *Cato Journal* (2015). A skeptical case that mining tends to monopoly, undermining the trust the system depends on.
- [Commodity, Scarcity, and Monetary Value Theory in Light of Bitcoin](https://nakamotoinstitute.org/library/commodity-scarcity-and-monetary-value-theory-in-light-of-bitcoin/) - Graf (2015), Satoshi Nakamoto Institute. Bitcoin as a scarce digital commodity, and what that means for theories of how money gets its value.
- [Bitcoin, the Regression Theorem, and the Emergence of a New Medium of Exchange](https://mises.org/quarterly-journal-austrian-economics/bitcoin-regression-theorem-and-emergence-new-medium-exchange) - Davidson and Block, *Quarterly Journal of Austrian Economics* (2015). Whether Mises's account of how money arises rules bitcoin out, and why the authors think it does not.
- [Bitcoin as Private Fiat: The Regression Theorem and the Limits of Nonanchored Digital Assets](https://mises.org/quarterly-journal-austrian-economics/bitcoin-private-fiat-regression-theorem-and-limits-nonanchored-digital-assets) - Arbulú, *Quarterly Journal of Austrian Economics* (2026). A critical reply: without non-monetary demand, bitcoin's value rests on expectations of continued acceptance.

## Mining, fees and payments

- [Majority Is Not Enough: Bitcoin Mining Is Vulnerable](https://arxiv.org/abs/1311.0243) - Eyal and Sirer, Financial Cryptography (2014). Selfish mining: how a pool with less than half the hashrate can earn more than its share by withholding blocks.
- [Analysis of Bitcoin Pooled Mining Reward Systems](https://arxiv.org/abs/1112.4980) - Rosenfeld, arXiv (2011). How mining pools split rewards among members, and the incentives each method creates.
- [The Bitcoin Mining Game](https://ledger.pitt.edu/ojs/ledger/article/view/13) - Houy, *Ledger* (2016). Mining as a race between miners of different sizes, and whether they have reason to include transactions.
- [Market Structure in Bitcoin Mining](https://www.nber.org/papers/w24242) - Ma, Gans and Tourky, NBER working paper (2018). Mining as a race in which free entry, not the number of miners, sets how many resources are used.
- [The Carbon Footprint of Bitcoin](https://ceepr.mit.edu/workingpaper/the-carbon-footprint-of-bitcoin/) - Stoll, Klaaßen and Gallersdörfer, MIT CEEPR working paper (2018), later in *Joule* (2019). Electricity use and emissions estimated from mining hardware and miners' locations.
- [The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments](https://lightning.network/lightning-network-paper.pdf) - Poon and Dryja (2016). The design of payment channels that settle on the main chain only when they open and close.
- [Cambridge Digital Mining Industry Report](https://www.jbs.cam.ac.uk/faculty-research/centres/alternative-finance/publications/cambridge-digital-mining-industry-report/) - Cambridge Centre for Alternative Finance (2025). A survey of 49 mining firms, about half the network's hashrate, on power sources and costs, hardware and its retirement, financing and moves into AI computing.

## Studies of the ledger

- [An Analysis of Anonymity in the Bitcoin System](https://arxiv.org/abs/1107.4524) - Reid and Harrigan, arXiv (2011). One of the first network analyses of the ledger, showing how addresses can be linked to users.
- [Structure and Anonymity of the Bitcoin Transaction Graph](https://doi.org/10.3390/fi5020237) - Ober, Katzenbeisser and Hamacher, *Future Internet* (2013). How many entities are active, how long they stay, and how coins are spread among them.
- [A Fistful of Bitcoins: Characterizing Payments Among Men with No Names](https://smeiklej.com/files/imc13.pdf) - Meiklejohn, Pomarole, Jordan, Levchenko, McCoy, Voelker and Savage, Internet Measurement Conference (2013). Linking addresses to services to follow how bitcoin flowed between exchanges, merchants and others.
- [Do the Rich Get Richer? An Empirical Analysis of the Bitcoin Transaction Network](https://doi.org/10.1371/journal.pone.0086197) - Kondor, Pósfai, Csabai and Vattay, *PLOS ONE* (2014). How wealth and connections in the transaction network grew and concentrated.
- [Bitcoin: Technical Background and Data Analysis](https://www.federalreserve.gov/econres/feds/bitcoin-technical-background-and-data-analysis.htm) - Badev and Chen, Federal Reserve Board FEDS working paper (2014). How much of the supply was actually used in transactions, and what the small payments of the time were.
- [An Inquiry into Money Laundering Tools in the Bitcoin Ecosystem](https://informationsecurity.uibk.ac.at/pdfs/MBB2013-ECRIME.pdf) - Möser, Böhme and Breuker, APWG eCrime (2013). Test payments through mixing services to see how well they hide where coins came from.
- [Price Manipulation in the Bitcoin Ecosystem](https://par.nsf.gov/servlets/purl/10066235) - Gandal, Hamrick, Moore and Oberman, *Journal of Monetary Economics* (2018). Leaked exchange records used to link suspicious trading to the 2013 price rise.

## Policy and central-bank reports

- [The Economics of Digital Currencies](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q3/the-economics-of-digital-currencies) - Ali, Barrdear, Clews and Southgate, Bank of England *Quarterly Bulletin* (2014 Q3). How far bitcoin works as money, and whether it posed risks to monetary or financial stability.
- [Virtual Currency Schemes](https://www.ecb.europa.eu/pub/pdf/other/virtualcurrencyschemes201210en.pdf) - European Central Bank (2012). An early central-bank assessment of Bitcoin, its monetary design and its risks.
- [Virtual Currency Schemes: A Further Analysis](https://ecb.eu/pub/pdf/other/virtualcurrencyschemesen.pdf) - European Central Bank (2015). The follow-up, on how use had developed and on the risks to users and payment systems.
- [Digital Currencies](https://www.bis.org/cpmi/publ/d137.htm) - Committee on Payments and Market Infrastructures, BIS (2015). What a currency with a distributed ledger means for payments and central banks.
- [Virtual Currencies and Beyond: Initial Considerations](https://www.imf.org/en/Publications/Staff-Discussion-Notes/Issues/2016/12/31/Virtual-Currencies-and-Beyond-Initial-Considerations-43618) - He and others, IMF Staff Discussion Note (2016). Whether bitcoin meets the functions of money, and the policy questions it raises.
- [Bitcoin Awareness and Usage in Canada](https://www.bankofcanada.ca/2017/12/staff-working-paper-2017-56/) - Henry, Huynh and Nicholls, Bank of Canada staff working paper (2017). A national survey of who has heard of bitcoin, who owns it and why.

## Data and dashboards

- [Bitview](https://bitview.space/) - Free hosted on-chain data from a full node: thousands of daily and per-block series on supply by coin age, holders, realized value, fees, mining and the unspent-output set, plus a daily US-dollar price. Series CC BY 4.0, with a public API. One of the data sources our studies use.
- [mempool.space](https://mempool.space/) - Open-source explorer for blocks, transactions, fees and the mempool, with a public API.
- [FRED: Coinbase Bitcoin price](https://fred.stlouisfed.org/series/CBBTCUSD) - A daily bitcoin price series in the Federal Reserve Bank of St. Louis database.
- [Google BigQuery: Bitcoin dataset](https://console.cloud.google.com/marketplace/product/bitcoin/crypto-bitcoin) - The full ledger as SQL tables of blocks, transactions, inputs and outputs. Needs a Google Cloud account; the dataset is covered by BigQuery's free 1 TB of queries a month.
- [Clark Moody Bitcoin Dashboard](https://bitcoin.clarkmoody.com/) - A one-page live view of network, fee, mining and supply figures.
- [bitcoin-etl](https://github.com/blockchain-etl/bitcoin-etl) - Open-source tools that export blocks and transactions from a node to JSON or CSV; used to build Google's BigQuery dataset.
- [mainnet observer](https://mainnet.observer/) - b10c. Open-source charts of how Bitcoin is used: transactions, payments, SegWit and Taproot adoption, fees, block space, mining pools and the unspent-coin set.
- [miningpool.observer](https://miningpool.observer/) - b10c. Compares the blocks pools actually mine with the blocks a standard node would have built, showing missing and conflicting transactions.
- [Johoe's Bitcoin Mempool Statistics](https://mempool.jhoenicke.de/) - Hoenicke. Long history of the mempool by fee level, from the operator's own node; open source, no ads.
- [mempool.space Lightning dashboard](https://mempool.space/lightning) - Live and historical Lightning Network capacity, channels, nodes and fees.
- [Cambridge Bitcoin Mining Map](https://ccaf.io/cbnsi/cbeci/mining_map) - Cambridge Centre for Alternative Finance. Estimated share of hashrate by country over time, with its method.
- [mempool.space mining dashboard](https://mempool.space/mining) - Hashrate, difficulty adjustments, block rewards and fees, and each pool's share of blocks.
- [Bitcoin network hashrate charts](https://bitcoin.sipa.be/) - sipa. Long-run charts of total hashrate, cumulative work and its growth rate, from the full history of the chain.
- [KIT Bitcoin network monitoring](https://www.dsn.kastel.kit.edu/bitcoin/) - Decentralized Systems and Network Services group, Karlsruhe Institute of Technology. Measurements of the peer-to-peer network (reachable nodes, software versions, how fast blocks and transactions spread), with raw data under CC BY 4.0.
- [ForkMonitor](https://forkmonitor.info/) - Watches nodes running different software versions and flags chain splits, stale blocks and inflation-check failures as they happen.
- [Fork Observer](https://fork.observer/) - b10c. Open-source monitor of stale blocks and short forks seen by a set of nodes, with RSS feeds.
- [Statoshi](https://statoshi.info/) - Public Grafana dashboards from an instrumented Bitcoin Core node: peers, mempool, bandwidth, validation timing and UTXO set stats.
- [Bitcoin Energy Consumption Index](https://digiconomist.net/bitcoin-energy-consumption) - Digiconomist. An economic estimate of mining's electricity use, carbon and e-waste, a more critical counterpart to Cambridge's figures.
- [BTC Map](https://btcmap.org/) - A community map of merchants that accept bitcoin, kept as open data in OpenStreetMap, with statistics on how listings change over time.

## Software

- [Bitcoin Core](https://bitcoincore.org/) - The reference full node. Running one is the most direct way to get the full ledger, and it is where our studies' chain data comes from.
- [Esplora](https://github.com/Blockstream/esplora) - Open-source (MIT) block explorer and HTTP API that can be run on your own node.
- [BlockSci](https://github.com/citp/BlockSci) - Kalodner and others, Princeton (USENIX Security 2020). An open-source platform for fast analysis of the full ledger, with a [paper](https://www.usenix.org/conference/usenixsecurity20/presentation/kalodner) on its design and uses.
- [Bitcoin Research Kit](https://github.com/bitcoinresearchkit/brk) - Open-source (MIT) code that computes on-chain series from your own node; it runs the free hosted Bitview (listed under Data and dashboards).
- [OpenTimestamps](https://opentimestamps.org/) - Free, open-source timestamping that anchors a file's hash in a Bitcoin block, so anyone can check it existed by a given date. We use it to prove our study plans were written down before we looked at the data.
- [BTC RPC Explorer](https://github.com/janoside/btc-rpc-explorer) - A self-hosted block explorer that runs on your own Bitcoin Core node.
- [mempool (source code)](https://github.com/mempool/mempool) - The open-source (AGPL-3.0) code behind mempool.space, for running your own mempool explorer and API.
- [electrs](https://github.com/romanz/electrs) - An efficient indexing server for the full ledger that runs beside your own node, used by many wallets and explorers.
- [bitcoin-utxo-dump](https://github.com/in3rsha/bitcoin-utxo-dump) - Reads Bitcoin Core's chainstate and writes every unspent coin to CSV for analysis.
- [python-bitcoin-blockchain-parser](https://github.com/alecalve/python-bitcoin-blockchain-parser) - A Python library that reads Bitcoin Core's raw block files directly, for analysis without the node's RPC.
- [SimLN](https://github.com/bitcoin-dev-project/sim-ln) - Generates realistic payment activity on a Lightning network, real or simulated, to study routing and liquidity.
- [CLoTH](https://github.com/marcono/cloth) - A Lightning Network payment simulator used in research on routing success and fees.
- [Warnet](https://github.com/bitcoin-dev-project/warnet) - Runs large networks of Bitcoin nodes in simulation to observe how the network behaves as a whole.

## Books and courses

- [Bitcoin and Cryptocurrency Technologies](https://bitcoinbook.cs.princeton.edu/) - Narayanan, Bonneau, Felten, Miller and Goldfeder, Princeton University Press (2016). A university textbook on how Bitcoin works, with chapters on mining incentives and the economics of the system; a free draft is on the book's site.
- [Mastering Bitcoin](https://github.com/bitcoinbook/bitcoinbook) - Antonopoulos and Harding, third edition (2023). The standard technical book on how Bitcoin works, free to read under CC BY-SA 4.0.
- [Blockchain and Money](https://ocw.mit.edu/courses/15-s12-blockchain-and-money-fall-2018/) - Gensler, MIT OpenCourseWare (2018). A graduate course with free lecture videos, starting from money, ledgers and Bitcoin.
- [Learning Bitcoin from the Command Line](https://github.com/BlockchainCommons/Learning-Bitcoin-from-the-Command-Line) - Blockchain Commons. A free hands-on course in running a node and making transactions with Bitcoin Core.
- [Mastering the Lightning Network](https://github.com/lnbook/lnbook) - Antonopoulos, Osuntokun and Pickhardt (2021). How payment channels and routing work, free to read under CC BY-SA 4.0.
- [Bitcoin and Cryptocurrency Technologies (course)](https://www.coursera.org/learn/cryptocurrency) - Narayanan and others, Princeton University on Coursera. The video course that goes with the textbook above, free to audit.
- [Bitcoin Protocol Development seminars](https://chaincode.gitbook.io/seminars/bitcoin-protocol-development) - Chaincode Labs. A free reading curriculum on how Bitcoin's protocol works and why it was designed that way.
- [Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/) - bitcoin.org. Reference documentation on blocks, transactions, wallets, mining and the peer-to-peer network.

## Following the research

- [Satoshi Nakamoto Institute library](https://nakamotoinstitute.org/library/) - A free library of Bitcoin's founding texts and earlier writing on money, from cypherpunk proposals to Austrian monetary theory.
- [Bitcoin Optech](https://bitcoinops.org/) - A weekly newsletter and topic index on changes to Bitcoin software, including fee and block-space features such as fee bumping.
- [Delving Bitcoin](https://delvingbitcoin.org/) - A public forum for detailed protocol discussion, with an Economics category.
- [Bitcoin Development Mailing List](https://groups.google.com/g/bitcoindev) - Where protocol changes, including fee and mining rules, are proposed and argued; archives go back to 2011.
- [MIT Digital Currency Initiative](https://www.dci.mit.edu/) - A university research group working on Bitcoin's protocol and security, with free publications and a newsletter.
- [Bitcoin Stack Exchange](https://bitcoin.stackexchange.com/) - Questions and answers on how Bitcoin works, from fee estimation to mining, written by developers and users.

## From The Economic Node

Our own work, listed separately so it is easy to tell apart from the independent work above. Every study comes with its open data (CC0), its code, and a plan written down before the data was looked at.

- [Research register](https://theeconomicnode.com/research/) - Every study and methods note we have published, with what it found and how solid that is.
- [Charts](https://theeconomicnode.com/charts/) - Every chart from the studies, grouped by topic, free to reuse under CC BY 4.0.
- [Data for teaching and research](https://theeconomicnode.com/data/) - Each study's CSV files with column descriptions, open questions and Python and R starter code, all CC0.
- [Data API](https://theeconomicnode.com/data/index.json) - Every published dataset as JSON, CSV and Parquet files, each with a datapackage.json that describes its columns. Free, with no key.
- [Bitcoin economics research index](https://theeconomicnode.com/research-index/) - The academic papers and reports on Bitcoin's economics that we have read in full, each with notes on what it found, how and on what data. Papers listed there are not repeated in this list.
- [Methods](https://theeconomicnode.com/methods/) - How we run the studies, and plain notes on what a full node can and cannot tell us.
- [Research program](https://theeconomicnode.com/releases/) - The questions we are working on now and what comes next.
- [Podcast](https://theeconomicnode.com/podcast/) - Each study read aloud (AI voice, disclosed).

## Contributing

Suggestions are welcome: open a pull request or an issue. Please read the [contribution guidelines](CONTRIBUTING.md) first. An entry needs to be about Bitcoin's economics, openly readable (or with an open version), and described in one neutral sentence.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, The Economic Node has waived all copyright and related rights to this list.
