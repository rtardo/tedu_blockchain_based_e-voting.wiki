# E-VOTING SYSTEM USING BLOCKCHAIN
## High Level Design Report


## Introduction

We need a more secure voting system in today's cultural and technological period. In certain countries, using paper ballots for voting is risky and expensive. Some voting systems are utilized in Japan, the United Kingdom, and Brazil, although they have limitations such as the possibility to influence votes and the difficulty in identifying whether or not you are allowed to vote. We picked blockchain technology to build a one-of-a-kind approach to voting that is more transparent, trustworthy, and reliable.


### Purpose Of The System

The purpose of the system is to provide a more secure and consistent way to make elections or similar notions that use voting for decision making. It aims to combine the blockchain technology, encryption and other technologies to enhance the voting experience. With this system we want to provide a better, easier and more convenient voting experience for everyone. This system also aims to decrease the risk that comes with using paper ballots. Other than this, the system can be thought of as a little help to the environment because it can decrease the paper usage in elections. 

### Design Goals

Response Time: The response time of the system should be short enough to add the vote of the users with ease and not make users wait while  the vote is registering to the system or the system should not make users wait much when they are logging in to the system.

Reliability: Voting process should be handled the same way for everyone in every way and the system should give the same responses and results to the same operations for everyone. It should not be inconsistent.

Security: The system should be secure in the case of outside attacks like hacking and other security breaches. Also, in the case of non-authorized people that are trying to access the system.

Usability: The system should also be compact enough to give the users a practical experience while they are using it. It should be easy to understand and get used to. It shouldn’t have difficult steps or complicated and clustered user interface.

Safety: A safe environment for the e-voting system should be maintained for the users, which should be able to protect the users’ private/important data and votes so that the livelihood of the users won’t be affected.

Adaptability: The system should be open to usage in every field that wants to use voting as a decision making tool. This can be schools, companies, governments, banks, etc. 




***


## Proposed Software Architecture

### Overview

We should say that the project will be completed by dealing with up-to-date technologies and not conventional methods. The reason for this is that the project is dependent on a type of blockchain technology, ethereum. Thus, software architectural features differ this project from a “customary” web application. Nevertheless, this will not cause any difficulties for the end-users (voter, admin, and electoral authority) as the use cases and GUI are quite simple and limited.

![](https://i.imgur.com/EPGmIGp.png)

![](https://i.imgur.com/GDbshSf.png)



### Subsystem Decomposition
**a)Voting App**
* For the Voting App part, we selected a three-tier architectural style: interface, business layer and storage. I have to say from the beginning that this architecture will be different from classical web architecture. The classical web apps consist of three stages: front-end, back-end and centralized database. Unlike classical web apps, there is no centralized database on Web 3.0 apps. Its back-end is handled by blockchain. Thus, it makes us build our decentralized app.
AppClient provides an interface to officers and voters on the interface section. Voters need to sign with their private keys to be able to submit their vote transaction to the Ethereum blockchain. EtheriumSigner is a login service and it handles this signing process.
EtheriumProvider is a gateway between the front-end and the back-end. When we want to interact with the data and smart contracts on a blockchain, we need to read one of the nodes on the blockchain . EtheriumProvider does it and AppClient can get the state on the blockchain thanks to EtheriumProvider.
DistributedDataStorage is a secondary chain solution(off-chain) and it serves for storing and accessing the data in a P2P network.

![](https://i.imgur.com/P1cESiP.png)

**b)Blockchain**
* SmartContracts provides the logic behind the app. EtheriumVirtualMachine executes SmartContracts, processes the state changes and ensures that all the nodes are at the same state.

![](https://i.imgur.com/1OMkEhf.png)

### Hardware/Software Mapping

* AppClient and EtheriumSigner will be locally installed on users' phones.          
We know that we need the EtheriumProvider to connect to the Etherium Blockchain. For that we can implement our own node. But it seems that we need more than the power of a laptop and normal network connection. There we should look for other options which are third party providers like Infura.
Our voting results reside on each node of the blockchain. It’s okay but as the number of voters increases, the cost of the app always increases. Because more users use the app, more costly it will be to maintain the state of the blockchain. Therefore we need DistributedDataStorage like IPFS. As it works like a distributed file system, it will be decentralized.


![](https://i.imgur.com/0MWZM4q.png)

### Persistent Data Management

This project does not employ a “usual” database. (However the access to the governmental database is required to the ID number and the password check, it is not a part of our proposed system.)
Decentralized storage, unlike a centralized server, consists of a peer-to-peer network of user-operators. That network stores some amount of the total data. For instance, votes are stored in the “nodes” of ethereum. This creates a powerful data storage and sharing environment because the data is stored across computers on the same network. Also, a log of activities, called a ledger, is saved too. This is where the strength of blockchain comes from because saving data with a ledger throughout the network minimizes the risk of data loss. With this feature, storage of persistent data is ensured. But here is a drawback: each node must be ready to store all of the data. Hence, in case of a great data expansion, continue running nodes become inefficient and system maintenance becomes too expensive. It is known that the Ethereum chain is around 1 TB. Since our system will be for election and voting purposes, it should be considered that it will not occupy a high volume area in this chain. Furthermore, the chain expands when new data is added to the end, requiring each node to reproduce all of the embedded data. This concept, which prevents the mentioned situation, is called blockchain-based persistence. 
Persistent data include the votes from the voter,  and the information kept within the Ethereum chain. When a voter votes, the choice is saved to Ethereum. The votes are saved as Enums. Votes stay on the Ethereum with no limitation of time and space, as explained before. The votes are going to be visible only to the electoral authorities since they are authorized for counting votes. Others cannot access the results without the permission of the electoral authorities.







### Access Control and Security

One of the crucial parts of this system is the access control and security part. 
To regulate the security part we intend to use passwords and ID numbers for the users and the admins but admins are specified as admins in the system so they can do their tasks and log in to the system as an admin. The ID and password is for authentication, to prove to the system who the users/admins are. The ID number and the password can be checked from the database of the government in an election, assuming that the system is used in that particular way. For each user there is a hash key that encrypts the password before saving or transmitting it, this is a way that the system tries to protect its users/voters. Also, when an election is happening, a key hash is used to encrypt the vote of the user/voter. One of the hardest problems to tackle is secure authentication and encryption so, for that case, we aim to use packages or algorithms that are widely reviewed and verified, which provide dependability and security.

To reach proper access control we should define which actor from the use cases we stated in the analysis report can access what. Users/Voters in the system can give votes but they cannot publish elections. Users/Voters cannot access votes other than theirs. On the other hand, Admins of the system can publish elections, also can give votes in the published elections but cannot access given votes of the users/voters. Also, Admins cannot access (to make changes or etc.) the election that they have published when the election is taking place or after the election is finished. For the results of the election, only electoral authorities can access vote counting results but they cannot access the published elections, the voting process or the votes. So, the access rights of these actors should be arranged accordingly  to not disturb the flow, the security and the reliability of the system.        


### Global Software Control

As the global control flow mechanism, we have the aim to use procedure-driven control mechanism. In the procedure-driven control mechanism, the input is waiting to be retrieved from the external users, who will be voters in our project. Although procedure-driven control mechanism is simple to use, it requires concurrency among the objects. The voters will be asked to enter their ID numbers and passwords of the e-voting system. If the login process becomes successful, the voters will be able to enter the voting page without a problem, however, if the password or ID number is incorrect, then the system is expected to print an error message, and return the entrance page. As the next step in case of a successful login, the user selects an election to vote for, afterwards, he/she votes for the candidate that he/she wants, and then the system requests for submit approval from the user. When the user approves the submission, the system adds the vote to the blockchain ultimately.
Operations in the e-voting system will take place according to the following order:

Login of the voter/user
Controlling of the information from the user database
Appearance of the voting page
Voting process in progress
Announcement of the voting results 
Exit from the system


### Boundary Conditions

There are several boundary conditions that we will take into consideration in the designing process of our e-voting system. Furthermore, additional use cases will be accomplished for each boundary condition. These conditions are:

Shutdown of the system in case of an attack: When an external attack towards the election system occurs, the system should be able to shut down itself and be inaccessible if it cannot cope with the attack.
Locking of the system in the case of three incorrect logins: If the user enters her ID and password information incorrectly more than three times, the system fails to be opened for a short duration.
Network and electricity cutoff: When a network or electricity cutoff occurs, the voting system should print an error message, which explains the users/voters about the situation.

***


## References

* https://nanopdf.com/download/system-design-2-se-wiki_pdf
* https://www.researchgate.net/figure/Traditional-web-application-architecture-vs-DApp-architecture_fig2_342343000
* https://loredanacirstea.medium.com/implementing-a-layer-2-decentralized-voting-mechanism-on-ethereum-with-noncustodial-onboarding-a7c7d26db241 
* https://cryptodreams.home.blog/2019/07/05/ethereum-geth-architecture/
* https://www.techtarget.com/searchsecurity/definition/access-control 
* Object-Oriented Software Engineering, Using UML, Patterns, and Java, 2nd Edition, by Bernd Bruegge and Allen H. Dutoit, Prentice-Hall, 2004.
