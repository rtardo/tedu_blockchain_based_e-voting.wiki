# E-VOTING SYSTEM USING BLOCKCHAIN
# TEST PLAN

For our system to give expected results, we need to think about and create lots of test
cases. We are all planning to take part in the testing process to really understand the whole
system and provide solutions accordingly. First, we are going to test our contract that makes
the voting process available. The content of this report consists of the tests of our contract. To
test the contract Javascript is going to be used, and we are going to carry out the test process
with beforeEach( ), describe( ), assert( ) and it( ) properties of Javascript. Secondly, we are
planning to test the ReactNative app part of our system after we complete and can be sure of
the properties of that part. This is not the final version of our test plan in the sense that we are
aiming to add more tests when needed as we continue on with the project.

***

## Test01: Check if admin is the creator of the contract

For the system to work properly we need to be sure that the admin and only the admin
is the one to create a contract for the voting process. To check this, a test situation is provided
in which someone, that we know the address of, creates a contract. This will make that
address the admin of the contract. Then, this situation can be tested by comparing the address
we know and getting the address of the creator of the contract in a different way. If they
match then this means that the original admin did actually create the contract and this part of
our system works properly.

***

## Test02: Check if the vote count of a party increases when a vote is given to that party

It is needed to check if the votes are counted properly in our system. If the votes are
not counted properly then there is no point of this system. To check this, a test situation can
be made in which we, firstly, get the current vote count of a party, then a vote is explicitly
given to that party. After this, it can be checked by getting the vote count of the party after we
give the vote and comparing this value with the vote count that we got before giving a new
vote to the party. If the after-vote count is greater by one than the before-vote count then this
means that votes are counted properly.

***

## Test03: Check if the construct of the contract creates as much space as the party name it got

To start the contract and hold the parties that are attending the voting, we need an
array. So, we need to check if our system can make enough space for the attendee that is
added. To check this, first of all, we can get the length of the array that contains the attendees.
Then, we can add a new party to the voting. After adding the party, we can get the new length
of the array. At last, we can compare the before-length and after-length of the array to see if
the system is following the right steps and working properly.

***

## Test04: Check if only the admin can declare the winner of the election, not any voter

We have an external function that is responsible for declaring the winner. However, it
can only be done by the admin of the election. Any user other than the admin should not be
able to declare a winner with the help of that function. This function returns a winning party.
In order to achieve this task, we have an unsigned integer variable for the index of the
winning party in the parties array. We also have another unsigned integer variable that keeps
the counts of the votes that have been given throughout the election process. This variable is
initially set to 0, since at the beginning, there are no votes. We have a for loop, and this loop
iterates through all of the parties that attend the election starting from index i. If the particular
party with the given index has number of votes that is more than the count of the votes, we
assign the number of the votes of the party at a specific index value to the vote counter
variable. We also assign the index value i to the winning index. Afterwards, we declare the
winner by assigning the corresponding party at the parties array to the winner variable.
We can check this by getting the address of the person who is trying to announce the
result and compare it with the address we know as the admin. If these addresses match then it
is the admin that is trying to declare the winner and not a random person.

***

## Test05: Check whether the contract can be deployed successfully or not

In the further test case of our project,we have to be ensured that the contract has been
deployed with success. In order to accomplish this, we should have enough ethers since every
transaction in the blockchain costs some amount of ethers. This is a very negligible amount,
yet we should make sure that we have enough ethers. As the next step, we should have a
connection to a test network. In our project, we are going to use the Rinkeby test network. An
environment that gives instant outputs of the compiled, and deployed contracts is also a
necessity. In our project, we are going to use Visual Studio Code for the implementation of
the code, and Remix IDE for the instant testing of our codes, in order to see whether it is
successfully deployed or not.
In our test code we can check this by getting the address of the deployed contract and
putting it in an assert( ).ok( ) statement. If this statement passes without any problems then
this means that the contract is deployed successfully.

***

## Test06: Check that voting authorization can only be done by the admin

To ensure that the system is operating safely, this case ensures that only the
administrator has the authority to allow a user to vote in an election. If a user other than the
administrator grants users the ability to vote, the system should throw an error. A test
scenario is provided to validate it, in which the contract creator (admin), whose address we
know, grants voting access to certain other addresses. This will compel those involved to
address the eligible voters. The situation can then be tested by allowing voters to vote from
addresses that have been identified as voters but have not been specified, rather than admin
address. If an error occurs, it means that the original administrator is the only one who can
approve people as voters and that this part of our system is functioning properly.

***

## Test07: Check that only authorized users can vote

The contract includes an external function in charge of voting. Only eligible voters
who have received permission from the election administrator are allowed to do so. The
system should generate an error if users who have not been identified as voters attempt to
vote. The aforementioned function increases a single party's total vote by one. A non-voter
with a known address is forced to vote to conduct this test. At this point, the system should
throw an error. The parties' vote totals are then compared to the vote totals of the previous
state. If the vote counts remain stable after that, it is clear that illegal users are unable to vote.

***

## Test08: Check that the admin cannot vote

We need to be sure that the admin cannot vote as an admin but vote as an ordinary
individual. The regulator of the election must vote without any privileges. This can be
considered as a democratic constraint. To check this, the admin authorizes his/her own user
address as a voter. At this point the system should throw an error. For further checking, the
admin votes as a voter. After receiving the error, the parties' vote totals are compared to the
prior state's vote totals. If the vote totals remain consistent, it is apparent that unauthorized
users are unable to vote (as mentioned in the previous test).

***

## Test09: Check that a voter can’t vote more than once

To ensure vote integrity, we have to be 100% sure that voters can not vote more than once. After a user who is eligible to vote, gives his/her vote, the function that handles the voting operation must throw an exception with a message on the second try. Also, we should check whether the votingState attribute of a user changes or not after voting.

***

## Test10: Check that there must be at least 2 party to elections start

An election with just one candidate would be absurd. That’s why an election with just one candidate shouldn’t be initiated. We check this condition on the constructor function. Therefore, we can test this case by starting a contract with just one candidate.If all goes well, an instance of the contract can not be initiated and an exception is thrown with a predetermined message.

***

## Test11: Check whether there aren’t  more than one winner party

There can be more than one candidate with the highest number of votes in an election. In this condition, the function that declares the winner, must give a string of draw as a result. Let’s say we have an election with two candidates: A and B. Also, We have two valid voter accounts. One votes for candidate A and other votes for B. After setting up the environment the way we want, if the resulting function gives A or B as a result, it means that the test fails.
