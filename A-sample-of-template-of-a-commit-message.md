This is a sample template of a commit message

```
<subject>
<BLANK LINE> 
<tickets>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
## Subject
The subject contains succinct description of the change. Make sure it provides enough information to tell the reader, what is the commit for.

### Rules
Imperative, present tense: "change" not "changed" nor "changes"
No dot (.) at the end
Length < 50 chars

## Ticket
The related ticket. Every commit message should have a ticket number to enable tooling to connect commits to tickets and vise versa.

### Rules
Use the ticket number of the ticket you are doing the commit for, which is never the pull request number
multiple ticket numbers are written on separate lines

## Body
Description of the commit. Answers:
Why ?: The body should include the motivation for the change
How ?: High level contrast this with previous behavior.

### Rules
Length < 72 chars per line

### Footer
The footer should contain any information about Breaking Changes.
Breaking changes: something which you know won’t work anymore after your changes or parts which might be affected afterwards
Answers:
What side effects does this change have?

### Rules
Up to two bullet points. More than two, means the commit does too much
Length < 50 chars per line