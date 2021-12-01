### E VOTING SYSTEM USING BLOCKCHAIN
### Analysis Report


## 1. Introduction
In today's culture and technology era, we need a safer voting mechanism. Voting papers  for voting are dangerous and expensive in certain countries. Some voting systems are used in countries such as Japan, the United Kingdom, and Brazil, but they have drawbacks such as the ability to manipulate voting and the difficulty in determining whether or not you are eligible to vote. We chose  blockchain technology to create a unique approach to evoke the system to make voting more transparent, secure and consistent.


***


## 2. Proposed System

### a. Overview

A 'chain' of blocks might be used as a basic rationalization. A block is a large collection of information. Mining is a process that collects and organizes information so that it may be used in a block. A scientific hash can be used to identify each block. Because every block can contain a hash of the preceding block, blocks will form a sequence starting with the first block ever, which is known as the Genesis Block. Using a connected list structure, all of the data may be linked together in this fashion. This system may also be simply defined as a ledger that is shared by all users in a system who are actively participating in the operation; this means that when the system changes, it is reflected in each user's ledger.


### b. Functional Requirements

_**Voter**_

>Title: Login Button
* Description: If entered username and password match, user is redirected to voting tab and system sends success message.
>Title: Elections Box
* Description: Users can select from available elections.
>Title: Start Voting Button
* Description: This button loads the e-ballot page of selected elections.
>Title: E-Ballot Component
* Description: Users can select only one candidate from the ballot.
>Title: Vote Button
* Description: Opens a Dialog with a confirm button that shows a warning message.
>Title: Confirm Button
* Description: If a user clicks the button, the voting process ends successfully and the system sends a success message.
>Title: My Votes Tab
* Description: In this section, users can see the elections that she/he voted for and his/her preferences.
>Title: Settings Tab
* Description: In this section, user can change the password.


_**Admin**_

>Title: Admin Panel
* Description: A page with create an election button
>Title: Set up an Election Button
* Description: Opens a page with add candidate and save buttons; candidate and election name text boxes.
>Title: Add Candidate Button
* Description: Ballot is added with the name on the text box if the text box is not empty.
>Title: Save Candidate Button
* Description: If there are at least 2 candidates and the election name text box is not empty, the election will be created.


### c. Nonfunctional Requirements

A safe environment of e-voting should be maintained for the users,which protects the users’ personal data and votes. Moreover, the response time should be short enough in order not to make users wait. The system should also be compact enough to give the users a practical experience while they are using it. Eligibility to vote for a particular citizen should be detected strictly. Since some countries are multilingual, a system that supports multiple languages for that country should be developed. The e-voting system should always be updated in order to avoid hacking. 

### d. Pseudo Requirements


When there are a limited number of individuals using a blockchain system, it is super efficient, but when there are a large number of people using it, it becomes laborious. So, since this will be a voting system that an entire nation would use simultaneously, another worry of this project is how to keep the service as efficient as possible even when a large number of people use it.
It's self-evident that keys are more difficult to crack. As a result, we'll need to create more complicated keys. However, the more complicated the keys are, the more processing power it takes to verify. And when a blockchain-based e voting system is implemented on a bigger scale, such as nationwide, it will have a significant impact on the government's budget.
Furthermore, great compute power will result in high energy   consumption, requiring far more electricity than centralized systems to keep nodes running and verifying processes.
One of the biggest disadvantages that e-voting systems may encounter is that internet connection opportunities may not be equal in all places, which could cause the voting process to be hampered.


### e. System Models

_**Scenarios**_
            
_Scenario 1:_
* User enters his/her information and logs in to the system.
* User chooses the election that they want to vote on.
* The e-ballot paper is displayed in the system.
* User casts a vote.
* He/She is then asked to confirm the vote.

_Scenario 2:_
* User enters his/her information.
* If the login information is wrong the system gives a denied further access message and also asks the user to try again.
        
_Scenario 3:_
* Admin enters the system.
* He/She creates an election.
* Adds the candidates to the election.
* Admin, then publishes that election.  
            

_**Use Case Models**_
            
Voting

![](https://i.imgur.com/SkGKKlV.png)

Creating Elections

![](https://i.imgur.com/l07BZG4.png)


_**Dynamic Models**_
        
_Voting Sequence Diagram_

![](https://i.imgur.com/457L63D.png)  
   

***


## 3. References

* http://www.cs.fsu.edu/~myers/cop3331/notes/requirements.html
* Blockchain Technology Based E-voting System, Prof. Anita A. Lahane, Junaid Patel, Talif Pathan and Prathmesh Potdar.
* Blockchain for Electronic Voting System—Review and Open
* Research Challenges, Uzma Jafar, Mohd Juzaiddin Ab Aziz and Zarina Shukur.
* Secure Digital Voting System based on Blockchain Technology, Kashif Mehboob Khan, Junaid Arshad, Muhammad Mubashir Khan.
* Design of Blockchain based e-Voting System for Vote Requirements, Seiwoong Choi, Jihun Kang and Kwang Sik Chung.
