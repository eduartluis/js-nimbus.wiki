**Welcome to the js-nimbus wiki!**

It aims to show how to guarantee that a string has balanced brackets from different approaches.

# Project Structure
## Modules
This is the project main folder, it contains the logic that we use to resolve the challenge.

## Test
In this folder, we are going to have all calls and data that we are gonna use to test our logic.

## Code
Javascript is the language utilized to apply the logic.


## Approaches
 ### Open Close Reading
We can see that every open bracket needs a closed one to be balanced. In this way, we can implement a logic that can read the string character by character and keep a count for the balanced branched. We can increase it if we found an open bracket and decrease it if it is a closed bracket. When we finish the reading our counter must be zero or if any time our counter is less than zero in the process our string is not balanced.



 ### Regular Expression
We can identify a recursive pattern in the balanced brackets.
_optinal_ we can **Clean** the String removing all the characters that aren't a bracket.
