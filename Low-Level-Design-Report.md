# E VOTING SYSTEM USING BLOCKCHAIN 
# Low-Level Design Report


## Introduction
The idea of blockchain is that it can be utilized to keep an eye on the information it records by not allowing that information to be modified. The strategy of the blockchain is that there are a big number of nodes and these big numbers of nodes protect the voting system from failures. Moreover, a big part of the nodes should reach a consensus for the new entries to become permanent since the new nodes precede earlier ones. In the end, thanks to this strategy, the system is able to defend itself against security related problems. The blockchain method can also be explained as a ledger which is shared amongst all active users in the system, meaning that when something is modified in the system this modification is reflected in every user’s ledger. 
The proposed e-voting system manages to make effective utilization of emerging blockchain technology, simply with a straightforward mobile app. Its client-side is an Android app for voters. The system is intended to ease and secure any voting process. In other words, the system provides a secure and easy-to-access voting environment, and acts as an e-ballot with a basic user interface for voters. For election authorities, the e-voting system secures and saves votes for them, easing the whole vote count process. For contestants, the system grants the assurance for the results by employing blockchain, and they can take action more quickly because the results are in their hands quickly.

In this project, the framework React Native will be used. Its major advantage is being cross-platform, which means it can be used for both Android and iOS application development. Also, it allows the utilization of platform-specific native UI components that enable the developers to develop native applications. Thus, using such a framework will provide code reusability; help to develop native applications which are optimized better for a specific platform; reduce development costs and time.
In the case of the application part, we need to point out that the web architecture of this application is going to be distinct from the usual web architectures. Back-end, front-end and centralized database are the main three stages of usual web architectures. However in Web 3.0 applications, there is not a centralized database like other web applications. The blockchain is responsible for the back-end part of the applications therefore, a decentralized app approach needs to be taken in our development. 
Our application is going to include a page to log in. After successful login, it directs the voter to pick which election they want to participate in. When the voter chooses the election the e-ballot is going to be displayed, the voter can cast their vote in this part. There is a small window that pops open when the voter wants to submit their vote asking them if they are sure of their vote. If the voter is sure of it then the vote is submitted to the system.
This e-voting system has lots of different interactions and parts. We tried to show how the overall logic of the system looks by class diagrams and some explanations. These diagrams show some parts of the blockchain or the overall look of the system. 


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

### Compile.js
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

## Implementation of DApp’s Front End

### App.js(Component)
* It imports Truffle, Web3 modules to connect an online network through the byte code and the abi.
* It imports React and React Native modules to create react native components.
* It prompts a sign in screen for users to login using requestAccount() function.
* It calls deploy() function to initialize to the smart contract after calling requestAccount() and sets contract and ballootData states by calling the smart contract, in the useEffect() hook function. Lastly, it returns addCandidate button along with CreateBalloot and ListBalloot components as a view(<View> is an equivalent of "<div>" tag in html).

### ListBalloot.jsx(Component)
* It increments the voter count of the candidate with the given id in the smart contract by using vote() function.
* It returns attributes of each candidate along with their own Vote buttons.

### CreateBalloot.jsx(Component)
* It returns input labels as a view for entering  properties of the new candidate.
* It sends  properties of the new candidate to the smart contract when the value of toggleModal state is changed.


### UML Class Diagram of Implementation of the DApp
![](https://i.imgur.com/BYKWxK7.png)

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

## Risks of the System

After some research, we realized that this system can be prone to some problems which lead to risks. One of these risks was the security problems or attacks that this system may encounter. Some security risks that might happen are; malware that would affect the voter, identity fraud, DNS attacks and spoofing. Another risk to mention is the possibility of fabrication or fraud of the elections. This might happen due to the malicious intentions of organizations which are able to see the results of the elections or admins that create and interact with the election processes. This can also happen because the organization which is maintaining the database has complete control over it. Taking advantage of this occurrence with bad intentions can lead up to altering of saved records. So, this means that there is a risk of the system being prone to fraud in elections and in counting of votes. The other risk of the system that we want to point out is the time problem. In some of the trials we made, the deployment of the contract took too long that it couldn’t be deployed. This is a huge risk, because we think that even though it takes a bit of time, the system should always be able to deploy the contract to prevent other problems. Also, this can create problems in a big scale election that includes nearly the whole population of a country. The last risk that can be encountered are the gas prices which are needed for deployment and/or transactions, during some research we saw that gas prices could become a problem since either the organization that is responsible for the election should pay for that or the voters. These gas prices also seem to be increasing. In the end, we need to keep in mind all these risks and move accordingly. 



***

## References

* Brugge,B.,&Dutoit,A.H.(2004).Object-Oriented Software Engineering, Using UML, Patterns, and Java.(2nd ed.).Prentice-Hall.
* UML Class Diagram Tutorial by Lucidchart: https://www.youtube.com/watch?v=UI6lqHOVHic 
* https://www.researchgate.net/publication/340647768_Software_Engineering_for_DApp_Smart_Contracts_managing_workers_Contracts
* https://reactnative.dev/docs/intro-react
