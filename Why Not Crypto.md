# Why Not Crypto?



## Performance

Blockchains are slow

Blockchains don't scale well.

## Development
- **Lack of sustained incentives for developers** - Developer incentives over time are a fundamental issue in crypto. For most protocols, such incentives are heavily front-ended around launch and insufficiently provided for over time.

## Business
- **Intellectual property isn’t generally owned or protected**; Developers have little or nothing in the way of contractual ties or limitations (e.g., non-compete, non-disclosure). That means developers can defect or take the work of others. These factors place a low ceiling on how much economic rent can be created and sustained.
- **Minimized profitability of utility protocols** - the cost of these must relatively low and deflationary for their adoption to be successful vs. non-distributed technologies.
- **Crypto Wash Trading** - [70% of crypto transactions are amongst traders themselves to inflate their holdings](https://arxiv.org/abs/2108.10984)
- [People don't want to run their own servers](https://moxie.org/2022/01/07/web3-first-impressions.html), a requirement of the blockchain for decentralization.
- Protocols[ adapt and improve slowly](https://signal.org/blog/the-ecosystem-is-moving/). 



## Security
- **Less layers of protection** - anyone can put themselves near anyone else by simply following them on social networks or keep others away by blocking their accounts. Anyone can likewise attempt to interact with any other by pinging the right IP addresses, for the purpose of anything from transactions to cyber invasions—no preexisting proximity required.
- **There is no undo**. We need more layers of protection, not less.
- **Security of Tooling** - Your bank account is visible, written into the blockchain, so the tools around that had better be secure
- Any blockchain system will have to coexist with other, more conventional systems. **Modern banking is designed to be reversible. Bitcoin is not.** That makes it hard to make the two compatible, and the result is often an insecurity
- [Blockchain solutions are worse than what they replace](https://www.schneier.com/blog/archives/2019/02/blockchain_and_.html): If your bitcoin exchange [gets hacked](https://www.wired.com/2014/03/bitcoin-exchange/), you lose all of your money. If your bitcoin wallet [gets hacked](https://www.ccn.com/breaking-numerous-bitcoin-wallets-may-have-been-compromised-by-rogue-developer), you lose all of your money. If you forget your login credentials, you lose all of your money. If there’s a [bug in the code](https://medium.com/new-alchemy/a-short-history-of-smart-contract-hacks-on-ethereum-1a30020b5fd) of your smart contract, you lose all of your money. If someone successfully [hacks the blockchain security](https://boingboing.net/2019/01/08/ethereum-classic-blockchain-su.html), you lose all of your money.
- **Exchanges get hacked**. Keys get lost. People get SIM swapped. Protocols get exploited. Risks compound because the systems themselves are complex.
- Decentralization Is Not Decentralized. 
	- Almost all dApps use either [Infura](https://infura.io/) or [Alchemy](https://www.alchemy.com/) in order to interact with the blockchain. When you connect a wallet like MetaMask to a dApp, MetaMask is just making calls to Infura! These client APIs are not using anything to verify blockchain state or authenticity.
	- The URL of an NFT often just points to some VPS running Apache. Anyone with access to that machine, anyone who buys that domain name in the future, or anyone who compromises that machine can change the image, title, description, etc for the NFT to whatever they’d like at any time. There’s nothing in the NFT spec that tells you what the image “should” be, or even allows you to confirm whether something is the “correct” image.
	- MetaMask displays your recent transactions by making an API call to etherscan, but this response is not authenticated. Etherscan calls Infura, and Infura calls Opensea. If an NFT is removed from OpenSea, it disappears from your wallet.

## Environment
- **Outsized energy use** - Crypto's environmental impact should scale sub-linearly to its economic impact. The “problem” is that proof-of-work mining will either go away in short order (in the event of failure) or consume up to 1% of the world’s energy if it grows to a $20 trillion global settlement layer.
- Trust (security) is bought at the expense of computational efficiency (electricity used in mining)

## DeFi
- **Exchange Risks** - Crypto funds aren’t FDIC insured. Hacks, exchange outages, and identity theft are possible. if users control their own wallets and lose the keys, they can lose their assets permanently. 
- **No Adjustable Monetary Policy** - Our central bank can’t respond to crypto booms and busts with adjustable monetary policy or serve as a lender of last resort. 
- **No easy off-ramps for money** - Banking access for crypto companies continues to present a single-point-of- failure risk for the industry. 
- **Taxation is a nightmare** - No structures to account for gains / losses / money movement
- **Volatility** - Crypto is risky and volatile. The fat early tail often makes money at the expense of the latecomers.
- **Lack of Reserves to Back Investments** - e.g. stablecoins, which promise that entries in that ledger correspond to demand deposits held in reserve. But without [[Glossary#Know Your Customer KYC|KYC]] requirements, companies like [Tether](https://tether.to/) could [lie about those reserves](https://www.theverge.com/22620464/tether-backing-cryptocurrency-stablecoin) when facing losses, and change the terms of the underlying agreement with users. Without any collateral backstop to offset the spiral, algorithmic stablecoins are dependent on outside “lenders of last resort” to bail them out during severe contractions. 
- **Manufactured Demand** - You need to reach a sufficient level of market capitalization and bootstrap enough liquidity to ensure fluctuations in demand won’t cause significant volatility in the stablecoin. However, in the absence of genuine early demand for a given stablecoin, you need to manufacture that demand through incentives to speculators.


## Logistical

- **Interoperability**
	- a wallet has to run on a mobile device or in your browser. Meanwhile, ethereum and other blockchains have been designed with the idea that it’s a network of peers, but not designed such that it’s really possible for your mobile device or your browser to be one of those peers
	- [Once a distributed ecosystem centralizes around a platform for convenience, it becomes the worst of both worlds](https://moxie.org/2022/01/07/web3-first-impressions.html): centralized control, but still distributed enough to become mired in time.


## NFTs

- NFTs don't give ownership rights or legal protections, just a pointer to an asset on the blockchain.
- NFTs don't include any metadata about the nature of the file itself, thus that content can be changed.


## Social
- **Human trust can't be replaced by algorithms and protocols**. Trust amongst humans is a social phenomenon, and something that must be built. There are two types of trust: earned trust and delegated trust, and crypto is perhaps minimizing the wrong the wrong one (earned) by its reliance on technology.
- **Diversity** - By design DAOs reward the early adopters and “in-crowd” first. That they formalize what we already know about governance: those with the money make the rules.


## Commentary
> At its core web3 is a vapid marketing campaign that attempts to reframe the public’s negative associations of crypto assets into a false narrative about disruption of legacy tech company hegemony. It is a distraction in the pursuit of selling more coins and continuing the gravy train of evading securities regulation. We see this manifest in the circularity in which the crypto and web3 movement talks about itself. It’s not about solving real consumer problems. The only problem to be solved by web3 is how to post-hoc rationalize its own existence.


