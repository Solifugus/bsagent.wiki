# The Overall Flow

Basically when a users enters a statement, the statement is passed into the BSAgent Engine which, interpreting according to its currently loaded botscript, takes decides upon a reaction and performs whatever actions sequences the chosen reaction holds.  Only a concurrently valid reaction may be chosen, based on any conditions it may have.  Actions may include things like remembering something, recalling something, or replying with something (for example).  All of this must be coded into the botscript.  

In processing a statement, the BSAgent Engine runs through its loaded botscript in order, from top to bottom.  Commands prior to any "Upon Hearing" directive, are executed unconditionally.  Actions after one "Upon hearing" directive but before the next, may only happen if the user's statement matches the pattern specified by the "Upon hearing" directive.  And furthermore, the action commands after a "Condition" directive are only validly chosable if the condition specified with it is concurrently true.

## Directives
Directives structure a script by separating where commands are and are not valid.  Directives are as follows:

### `Upon Hearing:text pattern`
Commands before the first "Upon Hearing" directive are executed with every user statement, in order.  Commands and "Consider If" directives are valid only when the "Upon Hearing" directive's specified pattern matches the user's statement, and only up to the next "Upon hearing" directive (or end of file). 

### `Consider If:condition`
Commands after a "Consider If" directive should only be valid if the directive's specified condition is true.  And among valid ones, only one may be chosen per user statement.  

## Commands
Available Commands are listed below.  For timings, a command may be suffixed with a timing specification such as " in 10 minutes" or "at 5:00pm".

**Mostly Useful Early in Script:**
* Synonyms word:other, words, with, same, meaning
* Group word:list, of, other, words
* Conjugate "word1" To "word2"
* Always Recall variable

**Mostly Useful As a Reaction:**
* Say "pattern"
* Remember "pattern"
* Recall "pattern"
* Forget "pattern"
* Expect "pattern" As "pattern"
* Interpret As "pattern"
* Request "RESTful call"

## Conditions

Conditions are specified logic.  The logic may comprise of pattern count comparisons plus And, Or, Not, and parenthesis.  For example: `Consider If: "[user]'s favorite food is [food]" > 3 Or "[user] likes all food"` will evaluate as true if the the variable "[user]" is currently assigned "Bob" and the following is currently remembered into memory:

    Bob's favorite food is cake
    Bob's favorite food is icecream
    Bob's favorite food is apples
    Bob likes all food

The first part of the condition is false because there are only 3 matches and it's asking for more than three matches.  However, the second part is true because there is at least one match to "[user] likes all food".  If no numerical operator is specified then zero matches is false and anything more is true.



