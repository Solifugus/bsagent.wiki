# The Overall Flow

Basically when a users enters a statement, the statement is passed into the BSAgent Engine which, interpreting according to its currently loaded botscript, takes decides upon a reaction and performs whatever actions sequences the chosen reaction holds.  Only a concurrently valid reaction may be chosen, based on any conditions it may have.  Actions may include things like remembering something, recalling something, or replying with something (for example).  All of this must be coded into the botscript.  

In processing a statement, the BSAgent Engine runs through its loaded botscript in order, from top to bottom.  Commands prior to any "Upon Hearing" directive, are executed unconditionally.  Actions after one "Upon hearing" directive but before the next, may only happen if the user's statement matches the pattern specified by the "Upon hearing" directive.  And furthermore, the action commands after a "Condition" directive are only validly chosable if the condition specified with it is concurrently true.

## Basic Example
***
`
blah
`