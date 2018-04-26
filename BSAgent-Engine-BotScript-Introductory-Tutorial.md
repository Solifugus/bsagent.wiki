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

* Say "pattern"
* Remember "pattern"
* Forget "pattern"


