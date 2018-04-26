# The Overall Flow

Basically when a users enters a statement, the statement is passed into the BSAgent Engine which, interpreting according to its currently loaded botscript, takes decides upon a reaction and performs whatever actions sequences the chosen reaction holds.  Only a concurrently valid reaction may be chosen, based on any conditions it may have.  Actions may include things like remembering something, recalling something, or replying with something (for example).  All of this must be coded into the botscript.  

In processing a statement, the BSAgent Engine runs through its loaded botscript in order, from top to bottom.  Commands prior to any "Upon Hearing" directive, are executed unconditionally.  Actions after one "Upon hearing" directive but before the next, may only happen if the user's statement matches the pattern specified by the "Upon hearing" directive.  And furthermore, the action commands after a "Condition" directive are only validly chosable if the condition specified with it is concurrently true.

## Basic Example
***
`
-- Synonyms specify that various words may be interpreted the same
Synonyms yes:yep, yeah, sure
Synonyms no:nah, nope
Synonyms hello:hi, howdy

-- Conjugations are terms to change when replying to the user.. 
Conjugate "me" To "you"
Conjugate "you" To "me"
Conjugate "my" To "your"
Conjugate "your To "my"

-- Variables to keep in working memory between statements
Always Recall it

-- On the opening of a new session with a user
Upon Hearing:~new session
    Say "Hello."
    Remember "said hello to user"

-- This is a way to program responses to "Hello"
Upon Hearing:hello
    If: "user name is [name]" = 0
        Say "What is your name?"
        Expect "[name]" As "My name is [name]."
    If: "user name is [user]" > 0 
        Say "So what can I do for you, [name]?"

-- This illustrates some logic that works with the above..
Upon Hearing:my name is [name]
    If:"user name is [already] > 0 
        Say "I thought your name was [already]? I will assume you have multiple names."
        Remember "user name is [name]"
    If:"user name is [known]" = 0
        Say "I will remember you, [name]."
        Remember "user name is [name]"

-- This illustrates how to forget something and to assume the user said something else ("Hello", in this case)
Upon Hearing "my name is not [name]"
    Forget "user name is [name]"
    Interpret As "Hello"

`