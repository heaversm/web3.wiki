# Development Areas

## Underdeveloped Areas
- **NFT infrastructure**
	- Marketplaces
	- Financialization primitives
	- creator tools
	- community-oriented business models
	- decentralized identity management / reputation management systems
	- NFT spec development
		- implement a description of the asset that is unchangeable
		- add ability to confirm that an asset is correct
- **DAO tooling** - An existential need right now across crypto communities, where voter apathy is reaching crisis levels and investments are taking far too long to process.
- **inter-protocol bridges** - Blockchain ecosystems remain divided, with limited transportation systems or international trading arrangements. Today there is still no scalable, decentralized, widely integrated protocol that moves value and data between blockchains without relying on trusted third parties. Instead users mostly rely on centralized intermediaries like exchanges and custodians to move value between blockchains, exposing them to **custodial risks and seizure/censorship risks**.
- **Standards** - without standards, crypto faces regulation, and investments will leave to places with less regulations. Should advocate for:
	- Holdings-based disclosures
	- Community reporting standards
	- Safe Harbor
- **Taxation** - currently no easy way to report earnings / losses
- NFT tools like:
	- wallets that verify JPG checksums, metadata, and hashes
	- NFT platforms that surface metadata to users more transparently
-   **creating tools to verify chain state on the client side**
-   **more use of decentralized data providers** like IPFS, Skynet, and Arweave



## Problem Areas

### Equal Access
- Massive information asymmetries in protocol “reporting” standards
- a steep technical learning curve
- limited risk management infrastructure (how do incumbents get compliance, legal, and accounting comfortable with some of these new structures) 

### Scalability
#### Paths to Scaling
- **Layer 1 Optimizations**: They all make different tradeoffs in the trilemma of decentralization, security, and transaction capacity.
- **Layer0 Interoperability**: networks will essentially be networks of interoperable chains with shared settlement layers.
- **Payment Channels**: This is what bitcoin’s lightning network uses. You lock funds in a channel, and can operate with other channels that adopt the same scripts. These are usually application specific: good for payments, but suboptimal for most other cases.
- **Sidechains** (e.g. [Gnosis](https://www.xdaichain.com/)): Sidechains plug into some Layer0/Layer 1 network, and are responsible for their own consensus security models.
- **Plasma**: Often called “child chains” because they are essentially copies of Ethereum, these are separate blockchains anchored to Ethereum through a trust-minimized bridge system. Each Plasma chain can use its own mechanism for validating transactions, but still uses the Ethereum blockchain as a final arbiter of truth.
- **Rollups** (e.g. [Optimism](https://www.optimism.io/) and Arbitrum): Rollups are mini- blockchains that move computation off of Ethereum. They separate state storage (the full transaction data - stored in the rollup chain), and the fingerprint of that state (pushed to the Layer 1), and “optimistically” assume that the fingerprint represents the correct transaction history on the rollup. Since Ethereum stores the fingerprint, it serves as the final arbiter of truth - enabling rollups to assume the security guarantees of Ethereum itself (“innocent until proven guilty”)
- **ZK-rollups**(e.g. [zkSync](https://zksync.io/)): ZK-rollups are fast because they use zero validity proofs, making them instantly verifiable and eliminating the need for a liquidity-sucking challenge period. They have also made strides on becoming EVM-compatible, with built-in compilers to support the execution of smart contracts written in Solidity and [Vyper](https://vyper.readthedocs.io/en/stable/). ZK-rollups to date have only supported a few discrete tasks like direct transfers and trading



## Questionable Areas

- how effectively can individuals decentralize?
- how well can individuals govern the open internet?


## Opportunities

- We should accept the premise that people will not run their own servers by designing systems that can distribute trust without having to distribute infrastructure
- Interoperable assets between games or environments (Mass Effect decisions and credits)
- Ability to continue an experience across platforms (Assassin's Creed from PC to Platstation)
- Decentralized data storage immune to outages
- Data Sovereignty - You own your data not the corporation (Brave BAT)
- DeSci - Decentralized science, aims to make scientific innovation more open, visible, and frictionless, all the way from publishing to funding ( [Molecule](https://www.molecule.to/), [VitaDAO](https://www.vitadao.com/))
- **Immutable Data**.  [Arweave](https://www.arweave.org/) is the library that hosts the books, while protocols like [The Graph](https://thegraph.com/en/) and [Kyve](https://www.kyve.network/) serve like librarians helping to index and query the books we need.