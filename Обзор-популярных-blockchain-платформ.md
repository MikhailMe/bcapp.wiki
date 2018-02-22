# BigchainDB
BigchainDB is an open source system that “starts with a big data distributed database and then adds blockchain characteristics — decentralized control, immutability and the transfer of digital assets”.

At a high level, one can communicate with a BigchainDB cluster (set of nodes) using the BigchainDB Client-Server HTTP API, or a wrapper for that API, such as the BigchainDB Python Driver. Each BigchainDB node runs BigchainDB Server and various other software. 

BigchainDB is complementary to decentralized storage, processing and communication building blocks. It can be used side by side with higher-level decentralized computing platforms and applications, and protocols for identity, financial assets, intellectual property and sidechains. BigchainDB fills a gap in the decentralized stack. 

BigchainDB is for developers and organizations looking for a queryable database with blockchain characteristics such as decentralization, immutability and the ability to treat anything stored in the database as an asset. Whether it’s atoms, bits or bytes of value, any real-world blockchain application needs performance. A perfect fit for BigchainDB.

> BigchainDB seeks to attain performance of 1 million writes per second throughput, storing petabytes of data, and sub-second latency.

## BigchainDB key features include:
* Each write is recorded on the blockchain database without the need for Merkle Trees or sidechains.
* Support for custom assets, transactions, permissions and transparency.
* Federation Consensus Model (federation of voting nodes).
* Supports public and private networks.
* Has no native currency — any asset, token or currency can be issued.
* Set permissions at transaction level.
* It is open source. Open sourced to the community so that everyone can use it and build their own applications on top of it.

### Consensus mechanism:
Federation of nodes with voting permissions

### Useful links:
* BigchainDB official website: https://www.bigchaindb.com/
* BigchainDB whitepaper: https://www.bigchaindb.com/whitepaper/bigchaindb-whitepaper.pdf
* BigchainDB roadmap: https://github.com/bigchaindb/org/blob/master/ROADMAP.md
________________________________________________________________________________________________________________
# Chain Core
Chain Core is a blockchain platform for issuing and transferring financial assets on a permissioned blockchain infrastructure. Chain Core runs on the open-source Chain Protocol.
Chain Core Developer Edition is free while the Chain Core Enterprise Edition is a commercial product.
The creation, control and transfer of assets are decentralised among participants on Chain blockchain networks. The operation of the network is governed by a federation — a designated set of entities. The assets on Chain blockchain networks include currencies, securities, derivatives, gift cards, and loyalty points.

Chain Core is software designed to operate and connect to highly scalable permissioned blockchain networks conforming to the Chain Protocol. Each network maintains a cryptographically-secured transaction log, known as a blockchain, which allows partipicants to define, issue, and transfer digital assets on a multi-asset shared ledger. Digital assets share a common, interoperable format and can represent any units of value that are guaranteed by a trusted issuer — such as currencies, bonds, securities, IOUs, or loyalty points. Each Chain Core holds a copy of the ledger and independently validates each update, or “block,” while a federation of block signers ensures global consistency of the ledger.

Chain Core Developer Edition is a free, downloadable version of Chain Core that is open source and licensed under the AGPL. Individuals and organizations use Chain Core Developer Edition to learn, experiment, and build prototypes.

## Chain core key features include:
* Native digital assets — currencies, securities etc.
* Role-based permissions for operating, accessing, and participating in a network.
* Support for multi-signature accounts.
* Federated consensus.
* Support for smart contracts.
* Transaction privacy.

### Consensus mechanism: Federated consensus

Under the federated consensus protocol, blocks are considered accepted once they have been signed by a specified quorum of block signers. This is implemented using a consensus program that checks an “M-of-N multisignature” rule, where N is the number of block signers, and M is the number of signatures required for a block to be accepted.
The program specifies the public keys of each of the N block signers. The signatures are passed in the arguments. The program checks the signatures against the prespecified public keys to confirm that they are valid signatures of the hash of the new block. New blocks may reuse the same consensus program or change it to a new one (as when members join and leave the federation) as long as a quorum of block signers approves the change.
The values of these parameters, M and N, can be tweaked according to business requirements or the security parameters of the network. The safety and liveness implications of these choices are described below.

### Useful links:
* Chain Core official website: https://chain.com
* Chain Core whitepaper: https://chain.com/docs/protocol/papers/whitepaper
________________________________________________________________________________________________________________
# Corda

Corda is an open-source distributed ledger platform with pluggable consensus  — “it supports multiple consensus providers employing different algorithms on the same network”.

Corda is an open source blockchain project, designed for business from the start. Only Corda allows you to build interoperable blockchain networks that transact in strict privacy. Corda’s smart contract technology allows businesses to transact directly, with value.

> Corda is probably the only distributed ledger platform with pluggable consensus.

## Corda’s key features include:
* Querying with SQL, join to external databases, bulk imports.
* Smart contracts that can be written in Java and other JVM languages
* Flow framework to manage communication and negotiation between participants
* Peer-to-peer network of nodes
* "Notary" infrastructure to validate uniqueness and sequencing of transactions without global broadcast
* Enables the development and deployment of distributed apps called CorDapps
* Written in Kotlin, targeting the JVM

### Consensus mechanism: Pluggable consensus

Corda does not use blockchain but instead makes use of pluggable notaries which are services that provide transaction ordering and timestamping. Notaries are composed of multiple mutually distrusting parties who use a standard consensus algorithm. A notary is responsible for validating transactions. Every state has an appointed notary.

#### Consensus can be divided into two parts:
* Consensus over state validity. Parties can reach certainty that a transaction is accepted by the contracts pointed to by the input and output states, and has all the required signatures. This is achieved by parties independently running the same contract code and validation logic.
* Consensus over state uniqueness. Parties can reach certainty the output states created in a transaction are the unique successors to the input states consumed by that transaction.

#### A network can have more than a single notary. Having multiples notaries add the following:
* Custom behaviour. A network can have both validating and privacy preserving Notaries. Parties can make a choice based on their specific requirements.
* Load balancing. Spreading the transaction load over multiple notaries will allow higher transaction throughput in the platform overall.
* Low latency. Latency could be minimized by choosing a notary physically closer the transacting parties.

### Useful links:
* Corda official website: https://www.corda.net
* Corda whitepaper: https://docs.corda.net/_static/corda-technical-whitepaper.pdf
* https://www.altoros.com/blog/r3-cev-unveils-distributed-ledger-with-pluggable-consensus/
________________________________________________________________________________________________________________
# Credits

CREDITS is a platfor with internal crypto currency CREDITS (CS). A new unique technical implementation of block, smart contracts and data exchange protocol.

CREDITS is an open block platform with standalone smart contracts and internal crypto currency. The platform is designed to create services for the block system using self-executing smart contracts and public data registry.

The platform can handle more than 1,000,000 transactions per second, performing an operation with a speed of 0.01 seconds, with minimal commissions. The CREDITS platform is the first completely autonomous system, complete in Turing, capable of creating services using cycles, schedules, a new extended API and other capabilities. The unique concept of implementing smart contracts radically differentiates CREDITS from other projects.

On the platform, you can create completely autonomous and independent applications, in particular, and finteh-services that work within the same platform, without the participation of other external systems.

With CREDITS can be implemented any financial and credit services that work autonomously on the block: trading, medicine, identification, stock exchanges, Internet of things and many others. CREDITS will become the basis of the progressive digital economy.

### Consensus mechanism:
Credits uses a variant of Proof of Stake (a leaderless two-phase commit algorithm with variable voting power).

### Useful links:
* Credits official website: https://credits.works/
* Credits documentation: https://credits.readthedocs.io/en/latest/
________________________________________________________________________________________________________________
# Domus Tower Blockchain
Domus Tower Blockchain is an interesting solution that has been designed for regulated environments such as securities trading where participants know each other and can independently decide whom to trust.

> According to its whitepaper, Domus Tower Blockchain has been “benchmarked at ingesting over 1 million transactions per second on hardware costing less than $50 per hour on Amazon’s Web Services with the potential to scale to greater than 10 million transactions per second”.

Data storage is contained in a Merkle directional acyclic graph (MerkleDAG) and nodes on this graph are referred to as “blocks”. The data transmitted to the blockchain is digitally signed and verified before it is written to a block.

## Domus Tower Blockchain’s key features include:
* Creation of linked blockchains where the assets of an account on one blockchain must match the liabilities on the account of another blockchain.
* Capability of recording a high rate of transactions in a scalable manner.
* Recording of double-entry balance sheet that tracks credits and debits.

### Consensus mechanism:
Any agent that has write access to a blockchain has 100% authority to write transactions to that chain. Authority is centralized under this model.

### Useful links:
* Domus Tower Blockchain official website http://domustower.com/
* Domus Tower Blockchain whitepaper http://domustower.com/domus-tower-blockchain-latest.pdf
________________________________________________________________________________________________________________
# Elements Blockchain Platform
Elements is an open source, protocol-level technology for extending the functionality of Bitcoin.

## Elements’ key features include:
* Confidential Assets — issue multiple assets who’s identifiers and amounts are blinded yet auditable.
* Confidential Transactions — keep the amounts transferred visible only to participants in the transaction and to designated entities.
* Additional opcodes — these include previously disabled opcodes (including string concatenation and substrings, integer shifts, and several bitwise operations), new DETERMINISTICRANDOM operation (which produces a random number within a range from a seed) and new CHECKSIGFROMSTACK operation (which verifies a signature against a message on the stack, rather than the spending transaction itself).
* Deterministic Pegs — which allow cross-chain transactions to be constructed in a decentralized fashion and tokens to be moved from one blockchain to another.
* Signed Blocks — this allows blocks can be cryptographically signed, thereby allowing the creator of the block to verify their identity in the future.
* Segregated Witness. Bitcoin transactions contain two things i.e. information about the effect on the ledger and data proving that the transaction is authorized. Using witness segregation, transaction IDs are redefined to only depend on the effect information and blocks commit separately to the witness data. This eliminates all known forms of transaction malleability.
* Relative Lock Time which allows a transaction to be time-locked.

### Useful links:
* Elements official website: https://elementsproject.org/
* Github page: https://github.com/ElementsProject/elements
________________________________________________________________________________________________________________
# Eris:db
Eris-db is a permissioned distributed ledger client that executes Ethereum smart contracts on a permissioned virtual machine.
## Eris’ key features include:
* Multiple interfaces
* Ethereum Virtual Machine
* Permissioned systems

### Consensus mechanism:
Byzantine fault-tolerant Tendermint consensus engine, which is a deposit based proof of stake protocol.

### Useful links:
Eris’ official website: https://monax.io/platform/db/
________________________________________________________________________________________________________________
# Ethereum

Ethereum is a decentralized platform that runs smart contracts: applications that run exactly as programmed without any possibility of downtime, censorship, fraud or third-party interference.

These apps run on a custom built blockchain, an enormously powerful shared global infrastructure that can move value around and represent the ownership of property.

This enables developers to create markets, store registries of debts or promises, move funds in accordance with instructions given long in the past (like a will or a futures contract) and many other things that have not been invented yet, all without a middleman or counterparty risk.

## Ethereum’s key features include:
* Ethereum Wallet — which facilitates holding crypto-assets as well as writing, deploying and using smart contracts.
* Creation of crypto-currencies
* Creation of democratic autonomous organizations (DAOs)
* Command line tools built in Go, C++, Python, Java etc.

### Consensus mechanism:
Ethash, a proof of work algorithm

### Useful links:
* Ethereum’s official website: https://ethereum.org/
* Ethereum whitepaper: https://github.com/ethereum/wiki/wiki/White-Paper
________________________________________________________________________________________________________________
# Hydrachain
HydraChain is an Ethereum extension for creating Permissioned Distributed Ledgers for private and consortium chains.

## HydraChain’s key features include:
* Full Compatibility with the Ethereum Protocol
* Accountable Validators
* Instant finality of blocks and no forks or reverts.
* Support for sub-second block times.
* New blocks are only created in the presence of pending transactions.
* Infrastructure for developing smart contracts in Python.
* Customizability of transaction fees, gas limits, genesis allocation, block time etc.
* Open Source

### Consensus mechanism:
Byzantine fault tolerant consensus protocol

### Useful links:
HydraChain official site: https://github.com/HydraChain/hydrachain
________________________________________________________________________________________________________________
# Hyperledger Fabric

Hyperledger Fabric supports the use of one or more networks, each managing different Assets, Agreements and Transactions between different sets of Member nodes.

## Hyperledger Fabric’s key features include:
* Query and update ledger using key-based lookups, range queries, and composite key queries.
* Read-only history queries.
* Transactions contain signatures of every endorsing peer and are submitted to ordering service
* Peers validate transactions against endorsement policies and enforce the policies
* A channel’s ledger contains a configuration block defining policies, access control lists, and other pertinent information
* Channel’s allow crypto materials to be derived from different certificate authorities

### Consensus mechanism:
Consensus is ultimately achieved when the order and results of a block’s transactions have met the explicit policy criteria checks.

### Useful links:
Hyperledger Fabric’s githib page: https://github.com/hyperledger/fabric
________________________________________________________________________________________________________________
# Hyperledger Iroha

Hyperledger Iroha is a “simple and modularized” distributed ledger system with emphasis on mobile application development.

### Consensus mechanism:
Sumeragi, a Byzantine Fault Tolerant consensus algorithm heavily inspired by the B-Chain algorithm.

### Useful links:
Hyperledger Iroha’s github page: https://github.com/hyperledger/iroha
________________________________________________________________________________________________________________
# Hyperledger Sawtooth Lake

Hyperledger Sawtooth Lake is a modular blockchain suite that supports both permissioned and permissionless deployments. Transaction business logic in Hyperledger Sawtooth Lake is decoupled from the consensus layer.

### Consensus mechanism:
Proof of Elapsed Time

### Useful links:
* Hyperledger Sawtooth’s official website: https://01.org/sawtooth/
* Hyperledger Sawtooth’s github page: https://github.com/hyperledger/sawtooth-core
* Hyperledger Sawtooth’s demo on “Bringing traceability and accountability to the supply chain”: https://01.org/sawtooth/seafood.html
* Hyperledger Sawtooth’s demo on “Enabling secure and efficient bond settlement”: https://01.org/sawtooth/bond.html
________________________________________________________________________________________________________________
# Multichain

Multichain is an open-source blockchain platform, based on bitcoin’s blockchain, for multi-asset financial transactions.

## Multichain’s key features include:
* Native multi-currency support.
* Atomic two- or multi-way exchanges of assets between participants.
* Permission management.
* Rapid deployment.
* Multiple networks can simultaneously be on a single server.
* Per-network custom parameter (permitted transaction types, confirmation times, minimum quantities, transaction rate and size limits).
* Data streams.

### Consensus mechanism:
Distributed consensus between identified block validators. This is similar to Practical Byzantine Fault Tolerance) with one validator per block, working in a round-robin type of fashion.

### Useful links:
* Multichain official site: http://www.multichain.com/developers/
* Multichain whitepaper: http://www.multichain.com/white-paper/
* YobiChain, an open source project for creating a private blockchain ecosystem preloaded with MultiChain and related tools: https://github.com/Primechain/yobichain
________________________________________________________________________________________________________________
# Openchain

Openchain is an open source distributed ledger system for issuing and managing digital assets.

## Openchain’s key features include:
* Tokens on Openchain can be pegged to Bitcoin, making it a sidechain.
* Smart contract modules.
* Unified API
* Assign aliases to users instead of using base-58 addresses.
* Multiple levels of control.
* Hierarchical account system allowing to set permissions at any level.
* Ability to have multiple Openchain instances replicating from each other.

### Consensus mechanism:
Partionned Consensus

### Useful links:
* Openchain’s official website: https://www.openchain.org/
* Openchain on github: https://github.com/openchain
________________________________________________________________________________________________________________
# Quorum

Quorum us an open source distributed ledger and smart contract platform based on Ethereum.

## Quorum’s key features include:
* Cakeshop — provides an easy to use graphic interface for working with Quorum networks, smart contracts, and APIs
* Ideal for applications requiring high speed and high throughput processing of private transactions

### Consensus mechanism:
Consensus model based on majority voting. Raft-based consensus model for faster blocktimes, transaction finality, and on-demand block creation.

### Useful links:
* Quorum’s official website: https://www.jpmorgan.com/country/US/EN/Quorum
* Quorum on github: https://github.com/jpmorganchase/quorum
________________________________________________________________________________________________________________
# Stellar

Stellar is an open-source, distributed payments infrastructure that connects banks, payments systems, and people. Stellar enables building of mobile wallets, banking tools, smart devices. It provides RESTful HTTP API servers called Horizon, which connect to Stellar Core, the backbone of the Stellar network.

### Consensus mechanism:
Stellar Consensus Protocol

### Useful links:
* Stellar official website: https://www.stellar.org
* Stellar Consensus Protocol: https://www.stellar.org/papers/stellar-consensus-protocol.pdf
________________________________________________________________________________________________________________
# Symbiont Assembly

Symbiont Assembly, inspired by Apache Kafka, is the distributed ledger that powers the Symbiont Smart Securities platform.

## Symbiont Assembly’s key features include:
* Capability to handle thousands of transactions per second.
* Assembly API — ReSTful, standard JSON over HTTP.