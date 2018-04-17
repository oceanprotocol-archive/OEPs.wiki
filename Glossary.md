The purpose of this page is to define common terms used in the Ocean Ecosystem:

[Publisher (Role)](#publisher-role)  
[Data Owner (Role)](#data-owner-role)  
[Provider(Role)](#provider-role)  
[Data Masher (Role)](#data-masher-role)  
[Consumer (Role)](#consumer-role)  
[Verifier (Role)](#verifier-role)  
[Curator (Role)](#curator-role)  
[Referrer (Role)](#referrer-role)  
[Marketplace](#marketplace)  
[Ocean token - Ọ](#ocean-token---Ọ)  
[Drops of X - ḌX](#drops-of-x---Ḍx)  
[Block rewards schedule](#block-rewards-schedule)  
[Block rewards function](#block-rewards-function)  
[Curation Market](#curation-market)  
[Proofed Curation Market (PCM)](#proofed-curation-market-pcm)  
[Bonding Curve](#bonding-curve)  
[Token Curated Registry (TCR)](#token-curated-registry-tcr)  
[Actors Registry](#actors-registry)  
[Keeper](#keeper)  
[ProtoKeeper](#protokeeper)  
[Service](#service)  
[Data Asset](#data-asset)  
[Operation](#operation)  
[Ocean Network](#ocean-network)  
[Ocean Protocol](#ocean-protocol)  
[Service Agreement](#service-agreement)  
[Proof](#proof)  
[Sprint](#sprint)  
[Data Hub](#data-hub)  
[Enterprise Data Hub (EDH)](#enterprise-data-hub-edh)  
[Decentralised Data Hub (DDH)](#decentralised-data-hub-ddh)  
[Data pipeline](#data-pipeline)  
[Adapter](#adapter)  
[Bridge](#bridge)  
[Value/liquidity adapter](#valueliquidity-adapter)  
[State/data adapter](#statedata-adapter)  
[Actor](#actor)  
[Contract](#contract)  



### Publisher (Role)
An individual or organisation that makes data available on the Ocean Network. In many cases this will also be the Data Owner.
### Data Owner (Role)
Data Owners are the original proprietor and purveyor of the data asset. They legally own the data intellectual property (IP) and can facilitate usage of their data assets when compliant with regulations.
### Provider (Role)
An individual or organisation that makes data services available to others on the Ocean Network.

Example include:
* Data asset providers (may also be the Publisher)
* Compute providers
* Machine learning algorithm providers

### Data Masher (Role)
An individual or organisation that provides a value-added service to the network by performing data cleansing, transformation, and normalization across multiple sets of data, effectively “mashing” data together. 

The resultsets of the data mash-up operations will be treated as unique data assets for use within Ocean. The metadata stored for such result sets will include the full provenance of the data, including the source datasets and the operations performed.

### Consumer (Role)
An individual or organisation who seeks to make use of data services on the Ocean Network. 

May interact either:
* Directly with the Ocean Network 
* Via a Marketplace or other client tools tools

### Verifier (Role)
A role performed by individuals or organisations that wish to validate that a Service Agreement has been successfully carried out. 

### Curator (Role)
An individual or organisation that invests stake in the provision of a service. A curator receives (probabilistic) block rewards when a service is accessed, based on their stake. A curator must make the service available when requested, so must also be a Provider.

### Referrer (Role)
An individual or organisation that directs interested consumers to appropriate data sets by any means. May be a participant in a relevant Marketplace, and may also invest stake as a Curator of these assets in order to earn block rewards.

### Marketplace
A solution connected to the Ocean Network that enables an market for data services. The marketplace may be specialised to particular industries, groups of companies or types of data.

Many marketplaces can co-exist and interoperate using the Ocean Protocol.

Key marketplace functions include:
1. Discovery - The ability to identify, promote, and curate assets or operations within an ecosystem;
2. Transactability - The ability to reach transactional Service Agreements between ecosystem stakeholders, facilitated by Tokens; and,
3. Verification - The ability to verify that transactions were sufficiently completed.

### Ocean token - Ọ
Ocean tokens are the main tokens of the network, the unit for buying/selling services and for block rewards. We denote Ocean tokens as “Ọ”.

### Drops of X - ḌX
A token measuring the amount of stake that a participant has in dataset/service X. Each dataset/service has its own token. Drops are derivative of Ocean tokens. Drops are denoted in “Ḍ”.

### Block rewards schedule
The function that describes how many Ocean tokens are minted as block rewards, over time.

### Block rewards function
The function that describes how minted Ocean tokens are distributed, based on value added to the system by actors.

### Curation Market
A decentralized mechanism for participants to stake on future popularity of an idea/meme/asset; as others stake then the cost to stake goes up; early adopters are rewarded with more stake at lower cost.

### Proofed Curation Market (PCM)
A decentralized mechanism for participants to stake on future popularity of an dataset/service; as others stake then the cost to stake goes up; early adopters are rewarded with more stake at lower cost. Additionally, they receive block rewards as a function of their stake if they make that dataset/service available when requested.

### Bonding Curve
A function: the price of drops of X (in Ocean tokens) as a function of the current supply of drops of X. This is the main relation in a Curation Market.
### Token Curated Registry (TCR)
A decentralized list, with incentives by existing list participants to maintain the list.

### Actors Registry
A TCR in Ocean that maintains a list of actors. This is how Ocean handles basic identity while remaining permissionless.

### Keeper
A decentralised node in the Ocean Network that maintains the state of the Blockchain and implements the Ocean Protocol core API.

### ProtoKeeper
Initial implementation of the Keeper node that provides a working implementation of the Ocean Protocol but does not offer full blockchain / proof capabilities. 

As such, it is suitable for use in a centralised / trusted environment but not for use via untrusted peers.

### Service
Generic name for functionality that is offered by Providers to Consumers on the Ocean Network and can be accessed via the Ocean Protocol.

### Data Asset
An asset that consists of pure data - typically a data set stored in a structured machine readable format.

### Operation
A data service that represents a transformation that can be applied to other services. 

In general, the invocation of an operation can be considered as a Tuple of the form:  
   (operation asset1 asset2 …… assetN)

Typically this would be used to implement compute operations on data assets (e.g. mashup algorithms, machine learning on private data, Data cleaning operations, anonymisation algorithms etc.)

### Ocean Network
The common substrate for data services that enables the operation of the Ocean Protocol.

### Ocean Protocol
The common set of API and standards that enables interoperable access to Services over the Ocean Network. The Ocean Protocol is implemented first and foremost by Keepers, delegating to Providers and Marketplaces as required.

### Service Agreement
A record of a contract created between consumers and providers regarding the provision of Services. The service agreement is enforced by the Keeper nodes and performance may be verified as necessary.

### Proof
A payload of data created by a provider to prove that a Service has been delivered in fulfillment of a Service Agreement.

Proofs may take different forms depending on the particular service and level of proof offered, likely forms are:
* A trusted (signed) receipt
* A cryptographic proof of service delivery				

### Sprint
Terminology used for specific thematic data projects conducted by Ocean partners in collaboration with governments (initially Singapore).

These typically include:
* Definition of use cases
* Onboarding of additional partners / data providers
* Data science work
* Development of trusted data framework
* Regulatory review
* Prototype / Proof of concept Ocean implementation (using demonstration code or ProtoKeepers etc. as needed)   
* Regulatory oversight of the technical platform and running of the use case on the platform - Sandbox

### Data Hub
Backend infrastructure that connects >1 services related to data. Services may include: source, ingestion, processing, persistence, consumption, discovery, governance

### Enterprise Data Hub (EDH)
A data hub running centralized, inside an enterprise.

### Decentralised Data Hub (DDH)
A data hub running as a public service network, i.e. blockchain-based. Ocean is a DDH.

### Data pipeline
A data pipeline orchestrates services in data hub.

### Adapter
A component (plug-in) that enables an Ocean Node to provide specific data services (e.g. S3 storage, compute).

### Bridge
A technology that bridges Ocean public service network to another service network, which may be centralized or decentralized. 

### Value/liquidity adapter
An adapter used to help pay for network services, by exchanging Ocean tokens with the network’s native token. E.g. with Infura or Interledger.

### State/data adapter
An adapter which links the proof that a service has been handled. E.g. with PolkaDot for state, TrueBit for proofs, IPLD for data.

### Actor
An entity registered on the Ocean Network that is able to perform actions using the Ocean Protocol.

### Contract
Formally is “A legal document that states and explains a formal agreement between two different people or groups, or the agreement itself”. In Ocean is a document that details the formal agreement between different parties (usually publisher, provider, consumer, marketplace) and the conditions applying.
