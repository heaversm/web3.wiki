# Web3 Glossary

##### BAT
[Basic attention token](https://basicattentiontoken.org/static-assets/documents/BasicAttentionTokenWhitePaper-4.pdf). 
- Compensates the browser user for attention while protecting privacy.
- Connects advertisers, publishers, and users
- Removes social and economic costs associated with existing ad networks (e.g., fraud, privacy violations, and malvertising)
- GIves better conversion to advertisers and higher yield to publishers

##### DAOs
An internet community with a balance sheet (e.g. [FWB](https://www.fwb.help/)). 

##### Decentralization

##### De-Fi

##### DID
The [W3C standard](https://www.w3.org/TR/did-core/) for decentralized identifiers

###### ESG
Environmental, Social, and Governance - New criteria by which investors look at assets to identify risk and growth.

##### Federated Service
A federation is a group of computing or network providers agreeing upon standards of operation in a collective fashion - e.g. to establish a shared protocol. Unfederated services do not require centralization. Once federated, it is difficult to make changes due to the requirement for consensus. 

##### Flippen
To overtake another currency on market cap

##### Gas
Gas is the name for a special unit used in Ethereum. It measures how much "work" an action or set of actions takes to perform: for example, to calculate one Keccak256 cryptographic hash it will take 30 gas each time a hash is calculated, plus a cost of 6 more gas for every 256 bits of data being hashed. Gas accounts for the volatility of cryptocurrencies, separating its value from the price of computation. 

Every transaction specifies the gas price it is willing to pay in ether for each unit of gas, allowing the market to decide the relationship between the price of ether and the cost of computing operations (as measured in gas).

If I provide an acceptable gas price, and then my transaction results in so much computational work that the combined gas costs go past the amount I attached as a fee, that gas counts as "spent" and I don't get it back. The miner will stop processing the transaction, revert any changes it made, but still include it in the blockchain as a "failed transaction", collecting the fees for it. This may seem harsh, but when you realise that the real work for the miner was in performing the computation, you can see that they will never get those resources back either.

If you set a very high gas price, you will end up paying lots of ether for only a few operations, just like setting a super high transaction fee in bitcoin. You'll definitely be prioritized to the front of the line, but your money is gone. If you provided a normal gas price, however, and just attached more ether than was needed to pay for the gas that your transaction consumed, the excess amount will be refunded back to you. Miners only charge you for the work that they actually do.

##### Gateway Exchange
Cryptocurrency exchange for initial purchases of major coins, which can later be transfered to primary (normal) exchanges.

##### Know Your Customer (KYC)
Financial industry standard protecting investors and advisors through policies such as risk management, customer acceptance policies, and transaction monitoring, which require that the advisor understands the client's financial situation and v.v., enforced in the U.S. through FINRA 2090. 

**Money**
Money is a debt ledger with three sub-functions:
1. Store of value
2. Means of payment
3. Unit of account.

##### Nakamoto Coefficient
Measures the speed of a network. The minimum number of entities in a given subsystem required to get to 51% of the total capacity. It is really a measure of censorship resistance. 

##### Non-Fungible Token (NFT)
A pointer to a unique blockchain transaction

###### Optimistic Rollup
Notarize transactions by sending their state to Ethereum to reduce number of transactions and optimize gas fees. e.g. [Optimism](https://www.optimism.io/)

##### Oracle

Decentralized oracle networks (DONs) enable the creation of [hybrid smart contracts](https://blog.chain.link/hybrid-smart-contracts-explained/), where on-chain code and off-chain infrastructure are combined to support advanced dApps that react to real-world events. ([source](https://chain.link/education/blockchain-oracles))

###### Protocol Controlled Value (PCV)
stablizes currencies to dollar		

#####  Proof of Stake
Miners are compensated for maintaining the network in proportion to the amount of the native network cryptoasset that they stake (i.e. put into escrow at risk of loss if they attempt to subvert the protocol). Like a taxi medallion system.

##### Proof of Work

##### Quadratic Funding
Quadratic Funding / Payments is a superset of Quadratic Voting, which is essentially a mechanism to ensure that people with more voting power do not have a larger influence on the voting. It does this by ensuring that the nth vote cost $n. Quadratic Funding ensures that each vote that Alice uses is marginally smaller in terms of influence and marginally bigger in terms of cost.


##### Segregated Witness (Segwit)

##### Sharding

##### Sidechain
A sidechain is a separate blockchain that is attached to its parent blockchain using a two-way peg. The two-way peg enables interchangeability of assets at a predetermined rate between the parent blockchain and the sidechain.


##### Social Scalability
Extending the number of important operations which humans can perform without thinking about them. [Source]([researcher Nick Szabo calls social scalability](https://unenumerated.blogspot.com/2017/02/money-blockchains-and-social-scalability.html))

*or*

Minimization of cognitive capacity required to anticipate how an increasingly large and diverse group of people might react to an action. [Source](https://hackernoon.com/social-scalability-the-most-important-idea-in-cryptocurrency-73d60e08b85a)

*measured by*:
- number of people who can beneficially participate in the institution
- the extra benefits an institution bestows on participants before the expected costs and harms exceed them

##### Scalability Trilemma
Holds that blockchains can only prioritize two out of three priorities between 
- scalability
- decentralization
- security

Ethereum prioritizes security and decentralization over scalability, which will be pushed to adjacent chains. [Solana](https://solana.com/) is pushing for speed, at the cost of some amount of centralization (the Solana Foundation is the only entity developing core nodes on the blockchain).

##### Stored Value

##### Total Value Locked (TVL)
Total value locked represents the number of assets that are currently being staked in a specific protocol, by looking at the supply, maximum supply, and current price. TVL for all crypto at 2021 EOY was $250 billion +

##### Web3
 The stack of protocols that enable fully decentralized applications.

##### ZK Rollups
Bundle thousands of transactions into one cryptographic validity proof (SNARK). e.g. [Starkware](https://starkware.co/)