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


|Term|Definition|
|-----------------------|--------------|
|<h4 id="publisher-role">Publisher (Role)</h4>|An individual or organisation that makes data available on the Ocean Network. In many cases this will also be the Data Owner.|
|<h4 id="data-owner">Data Owner (Role)</h4>|Data Owners are the original proprietor and purveyor of the data asset. They legally own the data intellectual property (IP) and can facilitate usage of their data assets when compliant with regulations.|
|<h4 id="provider-role">Provider (Role)</h4>|An individual or organisation that makes data services available to others on the Ocean Network. <br /><br />Example includes: <br /> - Data asset providers (may also be the Publisher) <br /> - Compute providers <br /> - Machine learning algorithm providers|
|<h4 id="data-masher-role">Data Masher (Role)</h4>|An individual or organisation that provides a value-added service to the network by performing data cleansing, transformation, and normalization across multiple sets of data, effectively "mashing" data together. <br /><br />The resultsets of the data mash-up operations will be treated as unique data assets for use within Ocean. The metadata stored for such result sets will include the full provenance of the data, including the source datasets and the operations performed.|
|<h4 id="consumer-role">Consumer (Role)</h4>|An individual or organisation who seeks to make use of data services on the Ocean Network. <br /><br />May interact either: <br /> - Directly with the Ocean Network<br /> - Via a Marketplace or other client tools tools|
|<h4 id="verifier">Verifier (Role)</h4>|A role performed by individuals or organisations that wish to validate that a Service Agreement has been successfully carried out.|
|<h4 id="curator-role">Curator (Role)|An individual or organisation that invests stake in the provision of a service. A curator receives (probabilistic) block rewards when a service is accessed, based on their stake. A curator must make the service available when requested, so must also be a Provider.|
|<h4 id="referrer-role">Referrer (Role)</h4>|An individual or organisation that directs interested consumers to appropriate data sets by any means. May be a participant in a relevant Marketplace, and may also invest stake as a Curator of these assets in order to earn block rewards.|
|<h4 id="marketplace">Marketplace</h4>|A solution connected to the Ocean Network that enables an market for data services. The marketplace may be specialised to particular industries, groups of companies or types of data.<br /><br />Many marketplaces can co-exist and interoperate using the Ocean Protocol.<br /><br />Key marketplace functions include:<br /> 1. Discovery - The ability to identify, promote, and curate assets or operations within an ecosystem; <br />2. Transactability - The ability to reach transactional Service Agreements between ecosystem stakeholders, facilitated by Tokens; and, <br />3. Verification - The ability to verify that transactions were sufficiently completed.|
|<h4 id="ocean-token---Ọ">Ocean token - Ọ</h4>|Ocean tokens are the main tokens of the network, the unit for buying/selling services and for block rewards. We denote Ocean tokens as “Ọ”.|
|<h4 id="drops-of-x---Ḍx">Drops of X - ḌX</h4>|A token measuring the amount of stake that a participant has in dataset/service X. Each dataset/service has its own token. Drops are derivative of Ocean tokens. Drops are denoted in “Ḍ”.|
|<h4 id="block-rewards-schedule">Block rewards schedule</h4>|The function that describes how many Ocean tokens are minted as block rewards, over time.|
|<h4 id="block-rewards-function">Block rewards function</h4>|The function that describes how minted Ocean tokens are distributed, based on value added to the system by actors.|
|<h4 id="curation-market">Curation Market</h4>|A decentralized mechanism for participants to stake on future popularity of an idea/meme/asset; as others stake then the cost to stake goes up; early adopters are rewarded with more stake at lower cost.| 
|<h4 id="proofed-curation-market-pcm">Proofed Curation Market (PCM)</h4>|A decentralized mechanism for participants to stake on future popularity of an dataset/service; as others stake then the cost to stake goes up; early adopters are rewarded with more stake at lower cost. Additionally, they receive block rewards as a function of their stake if they make that dataset/service available when requested.| 
|<h4 id="bonding-curve">Bonding Curve</h4>|A function: the price of drops of X (in Ocean tokens) as a function of the current supply of drops of X. This is the main relation in a Curation Market.|
|<h4 id="token-curated-registry-tcr">Token Curated Registry (TCR)</h4>|A decentralized list, with incentives by existing list participants to maintain the list.|
|<h4 id="actors-registry">Actors Registry</h4>|A TCR in Ocean that maintains a list of actors. This is how Ocean handles basic identity while remaining permissionless.|
|<h4 id="keeper">Keeper</h4>|A decentralised node in the Ocean Network that maintains the state of the Blockchain and implements the Ocean Protocol core API.|
|<h4 id="protokeeper">ProtoKeeper</h4>|Initial implementation of the Keeper node that provides a working implementation of the Ocean Protocol but does not offer full blockchain / proof capabilities.<br /><br />As such, it is suitable for use in a centralised / trusted environment but not for use via untrusted peers.|
|<h4 id="service">Service</h4>|Generic name for functionality that is offered by Providers to Consumers on the Ocean Network and can be accessed via the Ocean Protocol.|
|<h4 id="data-asset">Data Asset</h4>|An asset that consists of pure data - typically a data set stored in a structured machine readable format.|
|<h4 id="operation">Operation</h4>|A data service that represents a transformation that can be applied to other services. <br /><br />In general, the invocation of an operation can be considered as a Tuple of the form:<br />(operation asset1 asset2 …… assetN) <br /><br />Typically this would be used to implement compute operations on data assets (e.g. mashup algorithms, machine learning on private data, Data cleaning operations, anonymisation algorithms etc.)|
|<h4 id="ocean-network">Ocean Network</h4>|The common substrate for data services that enables the operation of the Ocean Protocol.|
|<h4 id="ocean-protocol">Ocean Protocol</h4>|The common set of API and standards that enables interoperable access to Services over the Ocean Network. The Ocean Protocol is implemented first and foremost by Keepers, delegating to Providers and Marketplaces as required.|
|<h4 id="service-agreement">Service Agreement|A record of a contract created between consumers and providers regarding the provision of Services. The service agreement is enforced by the Keeper nodes and performance may be verified as necessary.|
|<h4 id="proof">Proof</h4>|A payload of data created by a provider to prove that a Service has been delivered in fulfillment of a Service Agreement. <br /><br />Proofs may take different forms depending on the particular service and level of proof offered, likely forms are: <br /> - A trusted (signed) receipt <br />- A cryptographic proof of service delivery|
|<h4 id="sprint">Sprint</h4>|Terminology used for specific thematic data projects conducted by Ocean partners in collaboration with governments (initially Singapore). <br /><br />These typically include: <br /> - Definition of use cases <br /> - Onboarding of additional partners / data providers <br /> - Data science work <br /> - Development of trusted data framework <br /> - Regulatory review <br /> - Prototype / Proof of concept Ocean implementation (using demonstration code or ProtoKeepers etc. as needed) <br /> - Regulatory oversight of the technical platform and running of the use case on the platform - Sandbox|
|<h4 id="data-hub">Data Hub</h4>|Backend infrastructure that connects >1 services related to data. Services may include: source, ingestion, processing, persistence, consumption, discovery, governance|
|<h4 id="enterprise-data-hub-edh">Enterprise Data Hub (EDH)</h4>|A data hub running centralized, inside an enterprise.|
|<h4 id="decentralised-data-hub-ddh">Decentralised Data Hub (DDH)</h4>|A data hub running as a public service network, i.e. blockchain-based. Ocean is a DDH.|
|<h4 id="data-pipeline">Data pipeline</h4>|A data pipeline orchestrates services in data hub.|
|<h4 id="adapter">Adapter</h4>|A component (plug-in) that enables an Ocean Node to provide specific data services (e.g. S3 storage, compute).|
|<h4 id="bridge">Bridge</h4>|A technology that bridges Ocean public service network to another service network, which may be centralized or decentralized.|
|<h4 id="valueliquidity-adapter">Value/liquidity adapter</h4>|An adapter used to help pay for network services, by exchanging Ocean tokens with the network’s native token. E.g. with Infura or Interledger.|
|<h4 id="statedata-adapter">State/data adapter</h4>|An adapter which links the proof that a service has been handled. E.g. with PolkaDot for state, TrueBit for proofs, IPLD for data.|
|<h4 id="actor">Actor</h4>|An entity registered on the Ocean Network that is able to perform actions using the Ocean Protocol.|
|<h4 id="contract">Contract</h4>|Formally is “A legal document that states and explains a formal agreement between two different people or groups, or the agreement itself”. In Ocean is a document that details the formal agreement between different parties (usually publisher, provider, consumer, marketplace) and the conditions applying.|
