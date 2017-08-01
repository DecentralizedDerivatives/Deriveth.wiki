An OTC derivatives framework for Ethereum 

Many cryptocurrencies and smart contracts are beginning to take the form of financial derivatives. Although the technologies behind cryptocurrencies and distributed virtual machines are state-of-the-art, the underlying financial transactions fall under the category of traditional financial derivatives. U.S. customers currently have no choice for leveraged or bidirectional exposure to cryptocurrencies.  In addition, execution and compliance costs have rendered many traditional over-the-counter derivatives too costly for many participants.  The solution is in decentralized smart contract derivatives taking the form of fully collateralized, uncleared, capped swaps executed in a peer-to-peer manner through the Ethereum infrastructure. Growing volumes and efficiency on decentralized networks have created the appropriate environment to introduce standard contract formats and peer-peer execution of customizable derivative contracts.  

Disclaimer: This paper in no way intends to give legal advice or imply the thoughts or future actions of any regulatory agency.  For the decentralized swaps proposed in this paper, all reporting and eligibility requirements are the responsibilities of the individual parties involved in the swap.  

Table of Contents
* 	Introduction to Blockchains, Decentralized Application Platforms and Existing Concepts
* 	The Product
* 	Security and Legal Concerns
* 	Conclusion
* 	Notes and Further Reading

Introduction

Decentralized computing and blockchain technology has commenced the age of digital assets, and with it new methods of creating traditional financial assets.  The ability to transfer, store and trade computationally validated contracts anonymously and over completely distributed systems will fundamentally transform the way market participants manage risk.  Similar to how the internet enabled businesses to sell to anyone in the world, distributed virtual machines such as the Ethereum Virtual Machine (EVM) allow anyone to create and trade cryptocurrencies and derivative contracts without a central clearinghouse or exchange.  This solution will refer specifically to executing smart contracts on the EVM; however the concept can be applied to any decentralized computing application (e.g. Rootstock, Eris, Cosmos, etc.). Despite the seemingly complex nature of the underlying technology, most smart contracts and/or financial derivatives created on the EVM can be reduced to their basic nature of a financial swap.  Unlike traditional swaps however, a decentralized contract has no central counterparty and can be purposefully structured to eliminate counterparty risk.   


History – Bitcoin and Ethereum

Cryptocurrencies and blockchains originated from a paper in 2008 titled Bitcoin: A Peer-to-Peer Electronic Cash System.  This paper outlined the usage of a peer-to-peer network for generating the trust necessary for anonymous electronic transactions.  In January 2009, the bitcoin network came into existence.  Ethereum  began as an idea in 2013 by Vitalik Buterin.  The decentralized platform was specifically built to run smart contracts; applications that run as programmed on a blockchain based infrastructure. If a traditional blockchain can be thought of as a shared Excel document, Ethereum can be thought of as a shared computer, with users running the same validated programs.  

Smart Contracts

“Smart contracts” are a generalized term referring to the programs that run automatically or manually on a network. One example of a smart contract is a payment that is scheduled and then automatically executed at a certain time or on a certain condition.   The term smart contract though, is very loosely defined with many businesses using the term to mean any automated script not run on their own computer.  

Private vs Public ledgers

In order to provide a truly revolutionary product that removes intermediaries, reduces costs and provides true transparency, an immutable public ledger is essential.  Similar to the public, permissionless ledgers of Bitcoin and Ethereum, many companies are creating private ledgers that they claim provide better security than the aforementioned permissionless ledgers.  However blockchains and distributed computing are slow, redundant and extremely limiting.  The only reason one would desire to use a blockchain is due to a complete lack of trust in the counterparty to the transaction.  Companies that tout private blockchains for traditional (non-fully-collateralized) financial derivatives evidently trust their counterparties enough to pay margin upon request.  If trust is sufficient to extend a liability, how much more trust is required for an agreement upon a trusted third party to run a server?   

Whether one server runs the execution mechanisms of the transactions or the companies forge forward with a distributed ledger designed specifically to match buyers and sellers and process the trade; this system would no doubt qualify as an exchange or derivatives clearing organization (DCO).  If the system did not perform any of these functions, it would simply be a more streamlined back office.  Many companies building private ledgers may argue that their product does not qualify as an exchange or DCO due to the decentralized nature of the technology; however even if the exchange software is running on the client side, the software is created and maintained by one company and built to be an exchange.  


The Product

Below is an example of an over-the-counter (OTC) contract on the Ethereum network.  The base financial derivative described is a fully collateralized, uncleared, capped swap.  
For the swap, two parties would state a notional amount in Ether (e.g. 1,000 ETH), an end date for the swap (e.g. 7 days) and a cap limit in Ether (e.g. 100 Ether) that would be deposited into the contract.  A reference instrument and methodology would also be associated with the swap (e.g. BTC/USD).  In this contract, the two parties have an instrument that tracks the value of the Bitcoin/USD but neither party owns either underlying product.  
At the end of the 7 days, the contract would pay the parties the value of the change of the notional * the reference rate and the contract would be closed.  Figure 1 shows this contract.  





Although the contract in Figure 1 in many ways looks like a traditional rate swap, the difference lies in the creation of a swap that requires zero trust on behalf of your counterparty or a clearing party.  When entered, the cap limit acts as margin and is locked on the EVM in the contract.  The reference rate (BTC/USD in this case) is provided via an oracle (another contract) and the counterparty (Bob) is anonymous.  Since Bob is anonymous, this means that the idea of margin collection is a non-starter.  All losses and gains are capped at that of the initial deposit placed in the contract.  In this sense, the financial contract is a capped swap  that is fully collateralized.  
The return is specified by the formula:

* aM=Party A Cap Limit
* bM=Party B Cap Limit
* t=start date
* t+1=end date
* ∆Notional= 〖〖(Notional〗_(t+1)-Notional〗_t)/〖Notional〗_t

`if ∆Notional>0∶  Party A return=min⁡(bM,aM*∆Notional)`
`else: Party A return=min⁡(-aM,aM*∆Notional)  `

Note that the sample contract in Figure 1 uses a cryptocurrency as the reference rate however any product or rate can be used.  

Blockchain enabled OTC transparency

In the current OTC framework for most uncleared swaps, parties are matched by dealers who either take one side of the trade themselves or solicit other dealers / swap participants through a request-for-quote (RFQ) in which they shop around for the best price for their client.  This current black box of a model leaves customers reliant upon the tenacity and goodwill of their dealer to provide a desirable price.  This new model removes this reliance and places the responsibility of finding a counterparty on the participants themselves.  

The blockchain of the Ethereum network allows for any transaction (or in this case open contract) to be broadcast to all other nodes.  This RFQ-to-all model allows customers to set the price and details of the swap, broadcast the available transaction to the network and allow dealers or other customers to decide if they accept.  By standardizing contract formats and creating best practices for customers, a robust and truly transparent OTC market can be created on the Ethereum network. 
 
Details

Parties may create swaps by calling a Creator contract, which writes a swap contract for the party using a secure and standardized contract format.  Once the swap is written, ownership and execution of the swap are the responsibility of the party calling the Creator contract.  Regulators and counterparties, anonymous or otherwise, will know that any swap written by the Creator contract is secure and the details transparent.  Figure 2 displays a sample Creator contract.
 

Security and Legal Concerns

One of the greatest struggles faced by companies interacting with or utilizing cryptocurrencies and decentralized technology is regulatory uncertainty.  With strong anarchic roots and the potential to disrupt the traditional financial system, it is no wonder regulators have erred on the side of caution regarding these products.  The following section attempts to layout the U.S. regulatory framework for cryptocurrency derivatives and should give regulators ease to know that the existing law is being heeded and these products require no regulatory sandbox or relief.   

Securities, Commodities or Currency?

The first task of regulators and users is to determine what exactly cryptocurrencies are and what regulatory agency their use falls under.  Traditionally speaking cryptocurrencies fall into two separate categories: utility based versus derivative based. A crypto-currency is utility based if the value is in the coin itself.  An example of this would be Bitcoin, Ethereum, Monero, or many other traditional cryptocurrencies.  A derivative based cryptocurrency would be one which garners its value from some other source.  On Ethereum for instance, we can create a token that is pegged to the value of the U.S. dollar or the price of bitcoin.  Some tokens can even be created that are only valuable if an event happens (prediction market tokens), in which case the token could be a binary option.  Financial swaps (tokenized or not) are also derivatives.  Whether or not the cryptocurrency is a security depends on the nature of the derived value.  According to the Securities and Exchange Commission (SEC), a security is ‘a financial instrument that represents an ownership position in a publicly-traded corporation (stock), a creditor relationship with governmental body or a corporation (bond), or rights to ownership as represented by an option’.   Should the derived value of the token have any of the properties of a security (i.e. ownership, profit-sharing, etc.), the token would be a security and subject to SEC and not the Commodity Futures Trading Commission (CFTC) regulations.  

Like many other voices in the space (CoinCenter , CFTC, Houman Shadab ), besides some specifically designed cryptocurrencies, they do not meet the definition of a security.  In fact, much of the debate around Bitcoin was not if it was a security, but rather whether it was a currency or a commodity.  Since derivatives (specifically swaps contracts) are not a currency themselves, the underlying being either a currency or commodity continues the push toward CFTC regulation.  Note however that if the underlying of a derivative is an equity (e.g. Apple stock price), the product would fall under SEC jurisdiction.

Is the clearing mechanism legal?

Although financial swaps proposed on the Ethereum network are uncleared, the full collateralization renders the distinction moot.  Regulations on derivatives focus on three areas: who is holding customer funds, with whom does the ultimate risk lie in the case of a default, and who is matching counterparties.  The product proposed does not have an intermediary that holds customer funds, have any counterparty risk, and does not match counterparties.  All three aspects of the derivative are handled by the EVM and/or the participant(s). Although the decentralized network like the EVM as a whole could be considered and required to register as a DCM or DCO, forcing the Ethereum foundation to register would be an exercise in futility. Any regulatory effort requiring a technology to register as a financial firm would be a detrimental grandstand in a thinly veiled effort to protect incumbents.  Reporting requirements and customer safety can be enforced, however traditional classifications of registrants may not apply directly to decentralized networks.  There is no counterparty risk in a decentralized exchange as the entire system was built around not trusting one’s counterparty.  Contracts are built around the idea of unenforceability beyond the contract and incentives created by the contract.  Any clearing or registration mandate for certain products will only convolute the transaction, increase costs and force innovation underground.  Excepting the risk inherent in specific programs or applications, the only risk for the aforementioned swaps is that which resides in the system itself (hacking and network issues).  Central clearing parties (CCP’s) are not immune from this risk and although the potential dangers of Ethereum are unfamiliar, the value and security of the Ethereum network towers over that of any DCO applicant .  

The current regulatory landscape

There are high registration and regulatory compliance costs for traditional derivatives exchanges and intermediaries, which point to the need for a decentralized, peer-to-peer framework for derivatives execution. 

Current restrictions for OTC derivatives on Ethereum are numerous in the U.S. To start, many swaps will be off limits for participants on Ethereum.  If the swap is Made-Available-to-Trade (MAT), there are Swap-Execution-Facility (SEF) and clearing requirements. Any swap referring to equity performance will be regulated by the SEC and additional registration and regulatory requirements will apply.   Parties will also be required to report to Swap Data Repositories (SDRs).  Should no SDR accept these transactions, the reports can be filed manually to the CFTC.   Parties must also obtain a valid Legal Entity Identifier (LEI) for reporting purposes.  In addition to these requirements, currently only eligible contract participants (ECP’s) are able to enter into swaps on their own behalf.  These requirements include high net worth values and/or third parties with a registered status .  Other additional requirements and restrictions may also apply and parties should seek counsel for complete guidelines.  For the decentralized swaps proposed herein, all reporting and eligibility requirements are the responsibilities of the individual parties involved in the swap.  

As the space develops and more traditional players enter the market, swaps with more recognizable formats will begin to appear.  Arguably, Ethereum was meant to remove intermediaries; however the standard format and conventional terms of the contract could turn decentralized networks into automated clearinghouses, reducing costs for already familiar companies and products.  

Currently the CFTC and SEC have not exerted jurisdiction over the use of decentralized derivatives with any actions.  The nascent technology and lack of large players have made Ethereum more of an enigma than an outright violator of policy.  Promising speeches have been made by the current CFTC commissioner and by the Trump administration promoting innovation.  Although the recent rejection of several Bitcoin ETF’s indicate that the space is still seen as too obscure for main street investors, the rise of digital assets and the decentralization of costly intermediaries will continue.   No action relief or a formal rule could exempt U.S. retail participants from the ECP  requirement or the CFTC could decide to pass on jurisdiction, deeming the technology neither a commodity nor financial derivative within their purview.  As more liquidity moves to public blockchains, regulators should take the opportunity to monitor systematic risk, promote safe investor behavior and provide the foresight to not limit new technologies and opportunities. 

Conclusion

A decentralized framework for OTC peer-to-peer swaps will allow participants to engage in financial derivatives without the need for a centralized website, exchange or clearing house.  Smart contracts structured as capped, uncleared, fully collateralized swaps provide significant cost benefit and risk mitigation abilities to participants.  It is likely that these products will be under the regulation of the CFTC and in the U.S. are currently legal only with proper reporting and for eligible contract participants. The decentralization of derivatives in a trustless and central counterparty-less format has arrived.  As volumes on the Ethereum network and in cryptocurrencies grow, these contracts will provide a significant pool of capital to access for new and existing swap participants in cryptocurrency-based, custom and illiquid contracts.  

For those seeking to hold customer funds or enter into/ execute swaps on behalf of U.S. customers, full registration requirements can be found via the CFTC’s website and the National Futures Association’s website.     

The Decentralized Derivatives Association (DDA) has created full demos and sample code for creating decentralized swaps, scanning the blockchain for open swaps, viewing details and entering into these contracts.  We also provide many oracles for public use with methodology and detailed user guides.  Please visit our Github page for more information at: [Add link to Github profile]. 
If you are interested in customized oracles, need assistance in writing swaps contracts, or have questions about our methodology and/or services, please visit our website at [website].

Notes and Further Reading

* Bitcoin Whitepaper- https://bitcoin.org/bitcoin.pdf 
* Ethereum Whitepaper- https://github.com/ethereum/wiki/wiki/White-Paper  
