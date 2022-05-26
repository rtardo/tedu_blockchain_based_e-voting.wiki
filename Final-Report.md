# E-Voting Using Blockchain 

## Final Report

### Introduction

In the 21st century’s world, almost every field of our lives is surrounded with online applications, from buying concert tickets to making transactions between two banking accounts, even ordering the groceries on our shopping list. Due to its practicality, and rapidity, the number of people who prefer online to real-life in their everyday activities is increasing day by day. Although voting has not become that much prevalent in the online arena,  its usage has been observed in some national elections of countries such as the United Kingdom, and Japan. Therefore, the future of the electronic voting systems is brighter than we think. Since the electronic voting process would be more transparent, and safer than the old-school voting systems, when some systems ,such as Ethereum-based Blockchain is integrated to the process, we can easily say that electronic voting will be used by more people not only in national elections, but also smaller-scaled elections like elections of the company managers.
Our E-Voting Web application allows the eligible people to vote for the person who they want to be selected, and shows the final results of the election process when all of the voters finish their voting. In order to achieve this, each voter is connected to the website using their Metamask Accounts. Metamask is a Chrome browser-extension tool which controls the ethereum transaction traffic of the person who has the account. In Metamask, various networks can be used for testing purposes of the blockchain system, however, we used the Rinkeby Test Network while preparing our project. When the voter tries to vote for the person or the party that she wants, a pop-up screen of Metamask opens, and if the voter has enough Ethereum coins to conduct the transaction, Metamask lets her to end the voting process, and finally a certain amount of Ethereum is decreased from the voter’s account. From the administrator's perspective, we can say that only she has the right to assign voting rights to the people who will vote, and declare the winner of the election.

This Final Report includes the parts for the final architecture and design of the project, tools and technologies that were used throughout the development of the system, the contemporary issues related with the project, impact of engineering solutions, test results, and resources that we have used during the construction of the e-voting system.


***


**1.1 Object Design Trade-Offs**

The system should handle the tasks as rapidly as feasible, but doing so needs more memory, resulting in a trade-off between two factors: speed and memory. Furthermore, money is a significant factor that could cause a problem. The system should ensure that the overall costs of code design and implementation are kept to a minimum, but due to the faster processing rates, this will not be attainable. To summarize, in order to offer an efficient environment for voters, candidates, and administrators, a balance between these aspects should be maintained.
Expandability: The e-voting system will be scalable enough to accommodate a large number of users or voters from around the country. Each process should be run at a faster rate to achieve this. The system design costs, on the other hand, should be maintained to a minimum.

**Programmability**: All programs linked to the e-voting system should be written in a coding language that is acceptable. To apply blockchain properties throughout the system, for example, languages and frameworks like Solidity and JavaScript should be used.

**Maintainability**: When the system experiences a hardware or software-based error, it should be able to continue its user login, voting, and publication of voting results without fault or harm to itself. It should be able to recover from any probable crash that occurs during any of the three phases.

**Adaptability**: The system should be able to adapt to changes and deal with them independently.

**Availability**: When the user tries to use the system, the system should work as intended.

**Development Status and Cost**: The system design must consider both the potential level of hardware and software usage and the maximized cost of the entire organization.


***


### Final Architecture and Design

Our system right now consists of two parts; the blockchain part and the front-end part. For the blockchain part we have a smart contract which is based on Ethereum and written with Solidity. This contract is the part that creates the logic of the project. We deployed this contract to the test network Rinkeby. To deploy the contract to the network an array of participants is needed. This is because in an official version of our project we aim to get the list of participants from an authorized institution and create the election/poll accordingly. With the help of this contract we can make elections/polls. In this contract we have functions like making a user eligible to vote, the vote function for users to cast votes and a function that declares the winner of an election/a poll. Based on the contract that we have created, only an admin can start an election/a poll and only that admin can make users eligible to vote and declare the winner of those elections/polls. Also, based on our contract a voter only has one chance to vote each election/poll, after casting a vote a user is unable to cast a second one. The ‘transactions’ of this contract are considered as votes of the voters. Even though we do not deal with transmission of money in this project, the ‘transactions’ of this project have gas prices in the Ethereum system.

1. **VotingContract.sol**
* It’s the logic layer of our system.
* After it is compiled, bytecode(for blockchain) and ABI(application binary interface. For interacting with other apps) are created.
2. **compile.js**
* It imports modules for finding the path of the smart contract and reading and compiling(Solc) it.
* It reads and compiles the smart contract.
* It makes outputs of the compiled smart contract open to outer classes.
3. **deploy.js**
* It imports provider module of Truffle, To connect an online test network.
* It imports web3 to connect to an online blockchain.
* It imports outputs of compiled smart contracts.
* It feeds the provider with the given private key.
* It deploys bytecode to the online blockchain.

**The other part** of our project is the front-end part. For this part we made a very simple front-end with React. Firstly, to be able to interact with our contract, we compiled our contract before deploying it and this gave us a bytecode and abi (Application Binary Interface - ABI). By using this abi and the Web3 libraries we created our simple front-end. Creating a connection between our smart contract and front-end was one of the most challenging parts of our project. Our front-end is written in JavaScript. In our front-end we are able to show the participants and the vote buttons for each participant. We are able to show the participants by pulling that information from our contract which we connected with React and Web3. When we press a vote button, the MetaMask program pops up and asks us to confirm the transaction, it basically asks us to confirm our vote. After we confirm this our vote is submitted and the vote count of the participant we casted a vote to is increased. When we try to cast another vote MetaMask gives an error to us, which shows that we are not able to cast more than one vote. (To use this front-end a user needs to have a MetaMask account. If the user does not have one MetaMask asks them to create one to be able to vote.)

1. **lottery.js**
* Exports the VotingContract.json file and the address of the contract.
2. **web3.js**
* Implements the connection with MetaMask.
3. **App.js**
* It imports Web3 modules to connect an online network through the byte code and the abi.
* It imports React modules to create react components.
* Connects to our smart contract.
* If the connection is made it calls the address of the admin from the contract and sets it as the ‘manager’ of the system. (Since we don’t change anything in the contract we just want to get it, so we use the call() method.)
* Creates a ‘candidates’ array to get the participants from the contract. This is done with a call() method towards the contract.
* Sets the empty ballot state to be the ballot with participants included, to show it in the front-end and therefore to allow the voting.
* Has a vote function, which is connected to the vote buttons, that also deals with making the users eligible to vote. Transacts votes to the contract by using send() method. Also makes users eligible to vote with the send() method. (Here we make a change, we make a transaction so we use the send() method.)
* Gives votes with the help of the indices of the ‘candidates’ in the array.
* Returns a div element that allows us to see the front-end of the system on a web page.
* Shows the participants of the election/poll with their vote buttons.

***

### Tools and Technologies Used

* **_Ganache_**: Ganache is a personal blockchain that enables the building of Ethereum and Corda distributed applications quickly. Ganache may be used throughout the development cycle, allowing to develop, deploy, and test dApps in a secure and predictable environment. Ganache is available in all versions for Windows, Mac, and Linux. For testing our Solidity contract, we used Ganache to create a personal Ethereum Blockchain.
* **_Truffle_**: Truffle is a world-class development environment, testing framework, and asset pipeline for blockchains based on the Ethereum Virtual Machine (EVM), with the goal of making life easier for developers. It includes smart contract compilation, automated contract testing for rapid development, network management for deploying to any number of public and private networks, package management, an interactive console for direct contract communication, and an external script runner that runs scripts within a Truffle environment. Truffle is the api for our online eth network.
* **_web3.js_**: web3.js is a set of libraries that allows you to interact with a local or remote Ethereum node via HTTP or IPC. The Ethereum blockchain is interacted with by the web3 JavaScript library. It can retrieve user accounts, send transactions, interact with smart contracts, and do a variety of other things. It is the provider of the Project.
* **_Mocha_**:  Mocha is a feature-rich JavaScript test framework that runs on Node.js  and in the browser to make asynchronous testing easy and enjoyable. Mocha tests run serially, allowing for flexible and accurate reporting while mapping uncaught exceptions to the appropriate test cases. Mocha is compatible with the majority of JavaScript assertion libraries. We used mocha for testing.
* **_React.js_**: React is a free and open-source front-end JavaScript library for creating UI components-based user interfaces. Meta and a community of individual developers and companies maintain it. With frameworks such as Next.js, React can be used as a foundation for developing single-page, mobile, or server-rendered applications. The front-end side of the project is done by using React.
* **_Solidity_**: Solidity is an object-oriented programming language designed to generate smart contracts for use on several blockchain systems, the most prominent of which is Ethereum. It is designed for the development of smart contracts that run on the Ethereum Virtual Machine (EVM). It is the primary language of Ethereum. Our contract is written in Solidity.
* **_MetaMask_**: MetaMask is a cryptocurrency wallet that uses software to communicate with the Ethereum blockchain. It gives customers access to their Ethereum wallet via a browser extension or mobile app, which they can then use to connect with decentralized applications. MetaMask wallet is required for voting address.
* _Rinkeby_: Rinkeby is an Ethereum test network that permits blockchain development testing prior to deployment on the main Ethereum network, Mainnet.
* **_GitHub_**: GitHub is a provider of Git-based Internet hosting for software development and version control. It provides Git's distributed version control and source code management functionality, as well as its own. For each project, it provides access control as well as various collaboration capabilities such as bug tracking, feature requests, task management, continuous integration, and wikis. Instead of opening a website for the project, the team decided to use GitHub for publishing documentations and source code sharing.
* **_Visual Studio Code(VS Code)_**: It is a Microsoft source-code editor. Support for debugging, syntax highlighting, intelligent code completion, and embedded Git are among the features. It is compatible with a wide range of programming languages, including Java, JavaScript, Go, Node.js, Python, C++, and Fortran.

***

### Contemporary Issues

* **First** of all we would like to talk about some issues we faced in the making of our project. At the beginning of this project we were aiming to make an Android based application using React Native but then we changed it to React and made a web based system. We made this change because we had big problems with connecting our contract with React Native. We had serious problems with installment of React Native dependencies and packages. The versions of these installments didn’t match somehow and we found out that there were also bugs in the original dependencies/packages we needed to include in our project. This was to the point that we couldn’t even open a folder with React Native library and dependencies installed to create our project, it always resulted in errors. We tried everything to make React Native work; we took courses, we tried boilerplates and we tried different ways to make the installments (for example we were trying to make the installments using Node.js but we also tried it with ‘yarn’ which is an alternative for Node.js). But we couldn’t make the project work with React Native so we switched to React. React and React Native are both pretty new technologies but somehow there are more helpful resources and information about React than React Native. They are also very similar to each other. Since React provided more helpful resources and information to us we were able to develop our project using it.
* **Secondly**, we would like to talk about some issues regarding the overall e-voting using blockchain idea in the world. This system, as much as it seems very clean cut and proper, has pretty big problems following it. Blockchain is known to be secure but it is not invulnerable to cyber-attacks and security frauds. This means that people with malicious intent can take advantage of the vulnerabilities of blockchain and attack the system. There are examples of this around the world where attackers exploited the code, stole private keys and hacked an employee system. The system must both be anonymous and transparent, and it is very difficult to maintain this balance without compromising anything important. It is stated from specialists in MIT that even though current physical voting systems are not perfect, this blockchain e-voting system can make the risk of undetectable nation-wide election faults increase. They also stated that this system does not have an impact on turnout and it can even increase the rate of being deprived of the right to vote. They also stated that an increase in turnout can happen in the expanse of genuine assurance that votes were tallied at the moment that they were cast and not untraceably manipulated or dismissed. It is said that as long as conventional approaches like malware, zero-day exploits, and denial-of-service attacks remain as successful, then these problems will persist.  
* **Lastly**, we would like to introduce a novelty to this system for future development processes. After we spend lots of time trying to provide a novel addition to this project we can improve the admin part of our project. In this system, an admin has the authority to start an election/poll, make voters eligible to vote and announce results of the election/poll. So, even though the idea of this project is to break free from one authority taking care of processes, we end up in a conflict with this idea by making one admin have these abilities in our system. The system aims to make processes decentralized but end up being a bit centralized because of this. So, as a novelty, more than one admin can be introduced to the contract to make the whole process less dependent on one authority and more decentralized. There could be a group of admins, that do not work with each other in daily life, to take care of the election/poll processes.

***

### Impact of Engineering Solutions

1. Global Impact of Engineering Solutions
Due to the fact that many elections are being conducted with the usage of paper-based ballots in all over the world, and there are few examples of e-votings from the world in which Blockchain technology is involved, our e-voting web application will be a novel approach of organizing for both larger scale elections, such as political elections, or smaller scale elections, such as company management elections. Furthermore, since the Solidity contract, which is going to be used as the back-end building block of integrated Blockchain structure, is able to assign multiple admins to the election, we can say that the election system based on web application that we have developed becomes more decentralized compared to the previously introduced e-voting systems in the literature.

2. Economic Impact of Engineering Solutions
Unlike the current voting method, all processes in this system are carried out electronically. This means that all that is required to complete the voting process is a device with an internet connection on the voter side. For this reason, the proposed system seems to be a reasonable way to avoid paper, printing, poll workers, and other various stationery costs. Although this seems a great way for being cost-effective, the total cost of transactions in Ethereum is not free. Transaction cost is around 0.00015 ETH for the system now, but as the system grows, so will the costs. For example, the cost of an election to be completed nationwide would be quite high. In an environment where millions of voters vote in a limited time, transaction fees, which are volatile, will also increase. Therefore, it does not seem possible at the moment for the application to remain economical for a wide constituency. The labor and stationery profits obtained by using this system instead of the normal selection procedures may become meaningless due to the increasing transaction costs as the number of users increases.

3. Societal Impact of Engineering Solutions
Voting without going to a voting institution makes the overall process of the voters easier, and more practical. In addition, the system is very compact, understandable, and clear therefore, there will not be any ambiguities such as overfilling the option box of the particular election candidate. What is more is that because the Blockchain structure does not allow it to be changed after a transaction happens, it can be said that the system will be safe enough for an election process as well. Under the normal conditions of traditional elections, the results of the election do not become available until the night of that day, however in our application, the results will be published in much shorter time.


4. Environmental Impact of Engineering Solutions
A large number and amount of resources are required to complete conventional selection procedures. For example, paper is required for printing votes and fuel is required for transporting votes. Although it is thought at first glance that electronic voting will make a significant contribution to nature, the excessive power consumption of blockchain systems, which must work simultaneously, erodes the benefit in favor of nature. According to Columbia Climate School, Bitcoin, the world's largest cryptocurrency, currently consumes an estimated 150 terawatt-hours of electricity per year which is more than Argentina's whole consumption of 45 million people.

***

### Test Results

We used the JS framework Mocha, while we’re writing tests for our smart contract.We could deploy our smart contract in the local network, thanks to the Ganache. Ganache also provides many predefined accounts. That made testing easier.  

1. In the first test, We checked if the admin is the creator of the contract. The contract was deployed with the first account in the accounts array. Then, When the admin method was called, it gave the exact same address.
2. In the second test, We ensured that the vote count of a party increases when a vote is given to that party. The contract was deployed with the first account and we gave the second account the right to vote calling the makeEligibleToVote method. After setting the second account as a current account, the giveVote method with the first candidate was called. When we look up the numberOfVotes variable of the first candidate, We proved that the makeEligibleToVote  method worked.
3. In the third test, We want to know whether the candidates are added whilst initializing the contract. We initialized the contract with 3 candidates. Then, When we called the getPartyNumber method, it returned integer 3 which means the test passed.
4. This test ensures whether only the admin can declare the winner. The contract was deployed with the first account and we gave to the second account the right to vote calling the makeEligibleToVote method. After setting the second account as current account, the giveVote method with the first candidate was called. Then, we tried to call the declareWinner method but it returned an exception which means the passed.
5. In this test, deployment of the contract was intended to test. We already tested this case in previous cases.
6. In this test, we checked that voting authorization can only be done by the admin. The contract was deployed with the first account and after setting the second account as a current account, the makeEligibleToVote  method was called. It returned an exception as expected.
7. In this test, we checked that only authorized users can vote. The contract was deployed with the first account and after setting the second account as a current account, the giveVote  method was called. It returned an exception as expected.
8. In this test, we checked that the admin cannot vote. The contract was deployed with the first account. We gave the first account the right to vote calling the makeEligibleToVote method and called the giveVote method. It worked which means the test failed.
9. In this test, we want to ensure that a voter can’t vote more than once. The contract was deployed with the first account and we gave the second account the right to vote calling the makeEligibleToVote method. After setting the second account as a current account, the giveVote method with the first candidate was called. Then, when we tried the giveVote method, it returned an exception which means the test passed.
10. This test controls that there must be at least 2 parties for elections to start. We observed that the contract can be deployed with even one candidate name which means the test failed.
11. In the last case, we want to ensure that there can not be more than one winner candidate. The contract was deployed with the first account and we gave the second and third accounts the right to vote by calling the makeEligibleToVote method. After setting the second account as a current account, the giveVote method with the first candidate was called. After setting the third account as a current account, the giveVote method with the second candidate was called. When we look up to the string variable winner, its value was the name of the first candidate which means the test failed.


***

### Resources

* Park S., Specter M., Naurla N, Rivest R. L. Going from bad to worse: from Internet voting to blockchain voting.(2021, 16 February) Received from:[ https://academic.oup.com/cybersecurity/article/7/1/tyaa025/6137886](https://academic.oup.com/cybersecurity/article/7/1/tyaa025/6137886)
* Why Electronic Voting is Still a Bad Idea:[ https://www.youtube.com/watch?v=LkH2r-sNjQs](https://www.youtube.com/watch?v=LkH2r-sNjQs)
Introduction to Blockchain Security Issues  Vulnerabilities:[ https://www.youtube.com/watch?v=dl8Hl91siM8](https://www.youtube.com/watch?v=dl8Hl91siM8)
* https://trufflesuite.com/ganache/
* https://web3js.readthedocs.io/en/v1.7.3/
* https://en.wikipedia.org/wiki/Mocha_(JavaScript_framework)
* https://en.wikipedia.org/wiki/React_(JavaScript_library)
* https://medium.com/coinmonks/web3-js-ethereum-javascript-api-72f7b22e2f0a
* Cryptocurrency's Dirty Secret: Energy Consumption
* https://news.climate.columbia.edu/2022/05/04/cryptocurrency-energy/#:~:text=But%20crypto%20has%20a%20dirty,of%20Argentina%2C%20population%2045%20million.