- [Abstract](#Abstract)
- [Introduction](#Introduction)
- [Exchange Algorithm](#Exchange-Algorithm)
  * [Order Organization](#Order-Organization)
    + [Order Scheme](#Order-Scheme)
    + [Translated Orders](#Translated-Orders)
  * [Smart Contract](#Smart-Contract)
    + [Check Of Signature](#Check-Of-Signature)
    + [Full And Partial Execution Of Orders](#Full-And-Partial-Execution-Of-Orders)
    + [Validity](#Validity)
    + [Cancel Orders](#Cancel-Orders)
- [Decentralized Liquidity Layer](#Decentralized-Liquidity-Layer)
  * [DLL Algorithm](#DLL-Algorithm)
  * [Maker Motivation System](#Maker-Motivation-System)
- [KYC Algorithm](#KYC-Algorithm)
- [References](#References)
- [References](#References)

## Abstract
The document gives description for **Excalibur_** protocol, intended for exchange security/utility tokens of **ERC20** standard, which fulfills the **KYC** requirements and creates unified decentralized liquidity pool. The protocol is an open source, which is spread under the **Apache-2.0** license and contains the basic functional for decentralized trading. This release of the protocol gives an opportunity of using it for developing any decentralized application in networks which supports smart contracts **Solidity**. The major goal of developing this protocol is to provide legal and convenient exchange of **utility** and **security** assets.

## Introduction
At present, decentralized exchange offers full transparency of the process and possibility of exchanging assets without third parties. Thus, decentralized exchange strongly transforms the existing exchange market. Each user of cryptocurrency wallet can start using the exchange without registration, without going through the procedure **KYC** and without paying any state tax charges. Also, this model is user friendly, although despite all the advantages, decentralized exchanges today constitute a small percentage of the total exchange of cryptocurrency assets. In our opinion, there are several basic problems that need to be solved before decentralized exchanges are accepted in most of geographic locations and replace centralized exchanges:

1. **Stimulation of market making** - Absence of the system that can stimulate decentralized trades leads to significant decrease of the traders interest in decentralized platforms. Therefore, it is necessary to release an algorithm of incentives for creation of liquidity, which is fair for both exchanges and users who create liquidity.
1. **Regulation** - We believe that governments will increase surveillance under the exchange of cryptocurrencies and tokens. For that reason, the decentralized exchange protocol should be able to provide **Anti Money Laundering** and **Know Your Customer** procedures.
1. **Portfolio** - Most of the decentralized platforms do not provide an option for getting the detailed analysis of trades and making extracts to confirm the income. The **Excalibur _** protocol supports this opportunity – it would help users to interact with government agencies and declare their income.

## Exchange Algorithm  
At this stage, we give a review on the sequence of steps that are basic for the exchange of tokens of **ERC20** standard using the **Excalibur _** protocol:

<p align="center">
  <img src="https://github.com/xclbrio/styleGuide/blob/master/exchangeAlgorithm.svg">
</p>

1. **Maker** makes a deposit on a decentralized exchange contract (**DEX**) for getting an opportunity of making transactions and obtaining information about the current balance of the token **A**.
2. **Maker** creates an order for exchanging a token **A** on a token **B**, indicating preferred exchange rate, period of execution, and also signs the order with the private key.
3. **Maker** can share the created order by any arbitrary communication (messengers, e-mail, etc.).
4. **Taker** intercepts the order and decides whether to execute this order or not.
5. **Taker** makes a deposit on the contract **DEX** for information on the balance of token **B** and operations with it.
6. **Taker** submits a signed **Maker** order to the contract **DEX**.
7. Contract **DEX** verifies **Maker`s** signature, checks data whether the execution of the order has not expired, and the order has not being executed by someone else. In case all necessary conditions are followed, the contract exchanges tokens between the two parties according to specified rate.

### Order Organization
Each order is a data array, which consists of order parameters, hash and **Maker’s** signature. All the parameters are combined and hashed by using the **sha3 ()** function, then **Maker** signs the created hash order by using its private key. 

#### Order Scheme
This data scheme allows both parties of the transaction to exchange orders with each other directly by using any convenient means of communication.

Below is the order data scheme:

| Name | Type | Description |
|---|---|---|
| orderType| string  | Buy or Sell order  |
| maker  | string  |  Ethereum address of our Maker |
| tokenGet  | string  | The token address the Maker is requesting from the Taker |
| amountGet  | int (number)  | The amount of token the Maker is requesting from the Taker |
| tokenGive  | string  | The token address the Maker is offering |
| amountGive  | int (number)  | The amount of token the Maker is offering |
| expires  | int (number)  | When will the order expire (in Ethereum blocks) |
| expiresDateTime  | int (datetime)  | When will the order expire (in datetime) |
| nonce  | int (number)  | Random number to make order relatively unique |
| hash  | string  | Sha3() hash of order data |
| sig  |  string | Off-chain signature output |


#### Translated Orders
For creating liquidity, there must be public platforms where both buyers and sellers can base orders and execute them. Those places are decentralized exchanges (**DEX**), which unite all orders of its pool and transmit them to **Taker’s**. Apart from creating order books and visualization of the trades’ statistics, creators of **DEX** has an opportunity to imply their own operational fees. **DEX** is not finishing transactions on behalf of the market’s participants – it is done by participants themselves. 

<p align="center">
  <img src="https://github.com/xclbrio/styleGuide/blob/master/translatedOrders.svg">
</p>

### Smart Contract
The protocol of exchange is implemented as part of a smart contract on Ethereum blockchain - an **open source**, which does not charge any additional fees, except the gas cost on Ethereum network. Smart contract is written on **Solidity** language.

#### Check Of Signature
Smart-contract of the exchange checks signature of **Maker** with **ecRecover()** function, which takes hash and signature as arguments and gives back a public key, which creates a signature.

If the open key which turns back to **ecRecover** coincide with **Maker’s** signature, the signature is veritable. 
```
address publicKey = ecrecover(hash, signature(hash_));

if (ecrecover(sha3("\x19Ethereum Signed Message:\n32", hash_),v_,r_,s_) != maker_) throw;
```

#### Full And Partial Execution Of Orders
Smart-contract of protocol keeps information about each former order for preventing multiple performing of the same order. The links are kept in the structure of data, which compares 32-bites hash and Boolean value, which refers to the order’s condition. The probability of a hash concurrence in two different orders is almost zero.

**Taker** can partially execute the order. Several partial “performances” can be done on one order if the amount of “partial executions” does not exceed the total amount of the placed order:

```
Total units of tokenA to be filled (valueFill ≤ valueA)
```


#### Validity
Validity of order is defined by **Maker** at the moment of signaturing the order. Time within the limits of **EVM** is set by the timestamps of the blocks, which are changed each time a new block is extracted.

```
web3.eth.getBlockNumber()
```

Thus, the expiration status of the order does not depend on the time when **Taker**  transmits intention to execute an order, but depends on the time when the miner performs the function in EVM.

#### Cancel Orders
An unfulfilled order can be canceled by **Maker** through the cancellation feature in the smart contract.
The **Cancel()** function collates the hash order with the maximum order value (**valueA**) in the **orderFills** dictionary, preventing subsequent execution. Cancellation of the order costs gas and, therefore, the cancellation function is a kind of backup mechanism which works in case if any condition for the execution of the order can not be followed or the cancellation of the order that was placed previously.

As a rule, **Makers** should avoid transactions in the blockchain, setting the expiration time of the order in accordance with the frequency, that they intend to update their orders. One of the problems with this approach is that it can create situations where the manufacturer is trying to cancel its order at the same time which **Taker** is trying to execute the same warrant. One of the two sides of the deal will fail by wasting gas, depending on the sequence in which the two transactions are processed by the miner. Uncertainty regarding the sequence in which transactions are extracted can sometimes lead to undesirable results. This uncertainty may increase if the blockchain **Ethereum** experiences a significant lag in the processing of pending transactions.

## Decentralized Liquidity Layer
As the protocol **Excalibur _** contains a single standard of the order’s object, all products launched on the protocol will generate a large number of orders of one standard, which allows one **DEX** to provide users with orders created on others **DEX**. Thus, it is possible to implement a single global liquidity pool (**Decentralized Liquidity Layer**, **DLL**), which can be connected by any product using the **Excalibur _** protocol.

**DLL** is a decentralized (**P2P**) peer-to-peer network that runs above the main network **Ethereum**, and instantly allows to receive data on new generated orders from each network node. **DEX** can independently filter orders and decide which ones to show on its site. This solution allows to increase the level of liquidity at any, even just launched **DEX**, which has a small audience.

<p align="center">
  <img src="https://github.com/xclbrio/styleGuide/blob/master/decentralizedLiquidityLayer.svg">
</p>

Proceeding from the mentioned above liquidity problem, usage of **DLL** implies charges as a percentage of the commission for each **DEX** in the pool. This measure is necessary to motivate the creation of total liquidity, which will be described in the following sections.

### DLL Algorithm
**DLL** is a concept like the **Ethereum** and **Bitcoin** networks. In **DLL** there is also a stream of objects that needs to be calculated for a reward. In this concept, each **DEX** is a subpool with **Takers** users who can execute orders entering the subpool, for which **DEX** receives an award in the form of commission and may, at its discretion, share this reward with its users.

Each product that uses **Excalibur _** protocol for exchange and wants to connect to **DLL** must add the address of the admin wallet to the smart protocol contract. This address will identify the product in the global pool. Further, each **DEX** that participates in the global pool will sign each order created on this **DEX** using the address that was previously registered in the contract. Thus, when executing an order, you can always track which **DEX** it was created and limit the use of the global pool to **DEX** which is registered in it.

> (* Connection to the global pool may require the introduction of a certain number of tokens **EXL** if the community of holders establishes such condition. Token description **EXL** can be found in the following sections).

If the product is not registered in the global pool, it is still able to connect to the general flow of orders, but is not able to execute them, as the smart contract of protocol verifies the address of the order creator’s exchange and the address of the executor each time an exchange is done.

```
if (dexMakerAddress_ != dexTakerAddress_ && confirmedDllDex[dexMakerAddress_]) throw;
```

Thus, those **DEX** that are not registered in **DLL** can only execute own orders, i.e., those created by their local users.

### Maker Motivation System
Each **DEX** pays a certain percentage of commissions while using **DLL**. This fee is sent to a special contract **Storage** which provides a protocol token **EXL**.

Each token holder has a part of **Storage** assets proportional to the number of holder tokens. The holder can exchange their tokens at any time for a part of the assets that are in **Storage**.

The token is distributed once in a certain period of time according to a principle similar to **EOS ICO**, where once in a period a limited number of tokens were distributed among the participants in proportion to their nested part in **ETH**. **EXL** token is distributed between **DEX**, which participate in the global pool, in proportion to the volume of trades held in the global pool. The more orders signed by a specific **DEX** will be executed in a period, the more tokens will be received by this **DEX** at the time of distribution of tokens during this period.

The commission that the global pool charges with **DEX** is calculated by using the formula:



![text](https://github.com/ilyakmet/excaliburUI/blob/v0.1-dev/assets/formula.svg)

where:
- **MakerFee** – a commission rate applied by the EXC protocol for Makers operations 
- **TakerFee** -  the commission rate applied by the EXC protocol for Takers operations 
- **dexAMakerVolume** –liquidity Maker type operations done by / DEX A application during the estimated period
- **dexATakerVolume** –liquidity Taker type operations done by / DEX A application during the estimated period
- **PoolMakerVolume** - total amount of operations of liquidity Maker type processed by EXC protocol
- **PoolTakerVolume** – total amount of operations of liquidity Taker type processed by EXC protocol
- **dexATotalVolume** – total amount of all transactions done by the / DEX A application during the estimated period 
- **poolTotalVolume** – total amount of all transactions processed by EXC protocol during the estimated period 

Proposed algorithm provides an opportunity to take into consideration all key attributes of applications connected to the general pool of liquidity / DEX:
total contribution of each particular source of liquidity formation to the general exchange pool, and specificity of its participation as creator or user offered by liquidity pool. 
Below is a schematic example of determining the current value of the commission for an application / DEX connecting to the liquidity pool:

| EXC general FEE total including | 0,1% of exchange Volume |
|----------|:-------------:|
| EXC Maker FEE | 0,01% |
| EXC Maker FEE | 0,09% |

Applications / DEX connected to the protocol and the characteristics of their operational work:

| Indicators  |      Maker Volume      |  Taker Volume | Total Volume | Pool Maker Volume/Maker Volume | Pool Taker Volume/Taker Volume|
|----------|:-------------:|------:|------: |-----: |-----: |
| Pool A | 10 | 75 | 85 | 0,05 | 0,375 |
| Pool B | 20 | 5 | 25 | 0,1 | 0,025 |
| Pool C | 70 | 20 | 90 | 0,35 | 0,1 |
| Pool D | 50 | 100 | 150 | 0,25 | 0,5 |
| Pool E | 50 | 0 | 50 | 0,25 | 0 |
| Total Volume | 200 | 200 | 400 | 1,00 | 1,00 |

Fee estimation approach based on EXC Pool formula:

| Sources  |      Maker Fee      |  Taker Fee | Pool Maker Volume / EXC Maker Volume | Pool Taker Volume / EXC Taker Volume | DEX fee total based upon formula (Pool actual Fee)|
|----------|:-------------:|------:|------: |-----: |-----: |
| Pool A | 0,01% | 0,09% | 0,05 | 0,375 | 0,161176% = (0,01% х 0,05 + 0,09% х 0,375 ) / (85 /400)|
| Pool B | 0,01% | 0,09% | 0,1 | 0,025 | 0,052000% = (0,01% х 0,1 + 0,09% х 0,025 ) / (25 /400) |
| Pool C | 0,01% | 0,09% | 0,35 | 0,1 | 0,055556% = (0,01% х 0,35 + 0,09% х 0,1 ) / (90 /400) |
| Pool D | 0,01% | 0,09% | 0,25 | 0,5 | 0,126667% = (0,01% х 0,25 + 0,09% х 0,5 ) / (150 /400) |
| Pool E | 0,01% | 0,09% | 0,25 | 0 | 0,020000% = (0,01% х 0,25 + 0,09% х 0 ) / (50 /400) |
| Total | | | | | |

According to submitting data, we see that the aggregate fee set by the protocol in the amount of 0.1% of the exchange volume for the period is going to be distributed between its individual applications / DEX according to their contribution and role into the formation and use of total pool liquidity in the following sequence:

**EXC Total Fee income** = SUMM (**Pool A actual Fee** x **Pool A Total Volume** + **Pool В actual Fee** x **Pool В Total Volume** + **Pool С actual Fee** x **Pool С Total Volume** + **Pool D actual Fee** x **Pool D Total Volume** + **Pool E actual Fee** x **Pool E Total Volume**)

From the formula it can be seen that the more liquidity that **DEX** provides, the less commission the global pool charges on this **DEX**.
**EXL** token holders can set the price of connection to the global pool, which is calculated and paid in **EXL** equivalent. In order to pay for connection to the global pool, you need to send tokens to the protocol contract when registering the product address (for more information about the address, see [`DLL Algoritm`](https://github.com/xclbrio/wiki/wiki/Whitepaper#dll-algorithm)). **These tokens are burned and therefore stop turning over the network.**

With the help of the **EXL** token, holders can vote for:
* The duration of the liquidity calculation period, i.e., determine when the next token emission will occur.
* The number of tokens in the issue.
* The minimum percentage of the commission that must take **DEX** participating in the pool from its users who create orders.
* Change the commission of the global pool.
* Change the cost of access to the global pool. It is calculated in **EXL** tokens.

Therefore, the **EXL** token community completely controls the future token.

## KYC Algorithm
As mentioned above, we believe that a decentralized exchange of assets should meet the standards **KYC**, which does not allow the do an exchange without the risk of violating the laws of a state.

For the official launch, each **DEX** must obtain a license for the exchange in its location and a list of rules that interact with customers. Our protocol will help to simplify the procedure of verification of users, which will reduce the cost of developing **DEX** and the chance of losing a license due to illegal actions of customers of the exchange.

The basic implementation of this approach is to request and properly store the data provided by the user. All data are signed by a notary and can be claimed by state authorities in case of any disputable issues concerning the user’s activities at the decentralized site. Thus **DEX** is not responsible for the actions of the user and may transfer the proceedings to the appropriate authority.

At the moment, **KYC** model is under development and will be added to version **Excalibur_ 2.0**
##
## References
1. https://www.reddit.com/r/EtherDelta/comments/6kdiyl/smart_contract_overview/
1. https://media.consensys.net/state-of-decentralized-exchanges-2018-276dad340c79
1. https://medium.com/totle/decentralized-exchanges-three-types-that-will-be-essential-for-the-crypto-economy-91461b330f50