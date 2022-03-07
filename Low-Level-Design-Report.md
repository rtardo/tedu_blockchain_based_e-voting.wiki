# E VOTING SYSTEM USING BLOCKCHAIN 
# Low-Level Design Report


## Introduction
The proposed e-voting system manages to make effective utilization of emerging blockchain technology, simply with a straightforward mobile app. Its client-side is an Android app for voters. The system is intended to ease and secure any voting process. In other words, the system provides a secure and easy-to-access voting environment, and acts as an e-ballot with a basic user interface for voters. For election authorities, the e-voting system secures and saves votes for them, easing the whole vote count process. For contestants, the system grants the assurance for the results by employing blockchain, and they can take action more quickly because the results are in their hands quickly.
In this project, the framework React Native will be used. Its major advantage is being cross-platform, which means it can be used for both Android and iOS application development. Also, it allows the utilization of platform-specific native UI components that enable the developers to develop native applications. Thus, using such a framework will provide code reusability; help to develop native applications which are optimized better for a specific platform; reduce development costs and time.
This e-voting system has lots of different interactions and parts. We tried to show how the overall logic of the system looks by class diagrams and some explanations. These diagrams show some parts of the blockchain or the overall look of the system. We also tried to give some information about the application creation part. 

***

## Object design trade-offs

The system should handle the processes as quickly as possible, but this requires a higher usage of memory, thus this would create a trade-off between two factors, namely speed and memory. Furthermore, cost is another big issue that would result in a problem. The system should ensure that the overall costs that are included in the code design and implementation are minimized, however due to the higher speeds of processing, this would not be possible enough. To sum up, a balance between all factors should be established in order to provide an efficient environment for both voters, candidates and administrators. 

### Expandability: 
The e-voting system is going to be expandable enough in order to carry many users, or voters around the country inside of it. In order to achieve this, each process should be at a higher speed. However, the costs of the system design should also be kept at a minimized amount.

### Programmability: 
All of the codes related with the e-voting system should be implemented in an appropriate coding language. For example, in order to use blockchain properties along the system, languages and frameworks such as Solidity and JavaScript should be utilized.

### Maintainability: 
The system should be capable of carrying on its user login , voting and publication of voting results without a fault or damage on itself when it encounters a hardware or software-based error. It should be able to recover itself from any possible crash that can be occured throughout the all three processes.

### Adaptability: 
The system should be flexible to changes and deal with them without any other dependencies.

### Availability: 
The system should work as intended when a user is trying to use it.

### Development Status and Cost: 
The system design should include both the probable amount of hardware and software usage and maximized cost of the complete organization.

***

## Implementation of DApp’s Backend

### Ballot.sol
* It’s the logic layer of the dApp.
* After its compilation, bytecode(for blockchain) and ABI(application binary interface. For interacting with other apps) are created.
* ### Compile.js
* It imports modules for finding the path of the smart contract and reading and compiling(Solc) it.
* It reads and compiles the smart contract.
* It makes outputs of the compiled smart contract open to outer classes.
### Test.js
* It imports ganache module to create a local blockchain for testing purposes.
* It imports web3 to connect to the local blockchain.
* It imports outputs of compiled smart contracts.
* It deploys bytecode to the local blockchain, before each test.
### Deploy.js
* It imports provider module of Truffle, To connect an online test network.
* It imports web3 to connect to an online blockchain.
* It imports outputs of compiled smart contracts.
* It feeds the provider with the given private key.
* It deploys bytecode to the online blockchain.

### UML Class Diagram of Implementation of the DApp
![](https://i.imgur.com/yWObU3E.png)

***

## Class Interfaces
![](https://i.imgur.com/V90IWHi.png)

* Every Election has one or more Votes.
* A Voter can cast one Vote (for one Election).
* An Admin is a Voter too. So, Admin inherits Voter.
* An Admin can create zero-to-many Elections.
* An Election has at least two candidate Parties.
* An Election has one-to-many Votes.
* One Election can only have one Election Process.




























***

## References

* Brugge,B.,&Dutoit,A.H.(2004).Object-Oriented Software Engineering, Using UML, Patterns, and Java.(2nd ed.).Prentice-Hall.
* UML Class Diagram Tutorial by Lucidchart: https://www.youtube.com/watch?v=UI6lqHOVHic 
* https://www.researchgate.net/publication/340647768_Software_Engineering_for_DApp_Smart_Contracts_managing_workers_Contracts
