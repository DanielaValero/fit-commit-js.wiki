# Why to care
Place yourself as a code reviewer, or a refactorer of some code (your's or another's). 

**What do you want to know first?**
What, in a functional way, is changed by the commit. Not the files or how programmatically it was done. The reason behind it. So, in two points,

1. Should document why a patch has been added to the project, and why the code is changed the way it is.
2. Should tell why adding "c != d" to  "if(a == b || c.equals(d))" was a good idea. So, when using "blame"  you know the reason the code does what it does.

# The seven rules of a good commit message

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

Read the whys in: [(4)](http://chris.beams.io/posts/git-commit/#seven-rules)

#FAQs

## Why Imperative present tense?
This puts you into the right mindset: you describe what the commit makes the project do.

## Where did you take the idea for the subject line?
The first line should always be [50 characters](http://stopwritingramblingcommitmessages.com/) or less and that it should be followed by a blank line.

Taken from [(1)](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message)

## Where did you get the idea for the commit message description?

The description must be formatted have no more than 72 characters per line (see [(1)](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message) why this is a good idea).
Answer these questions using a decent writing style [(5)](Programmers Are Writers):

**Why is this change necessary?**
* This question tells reviewers of your pull request what to expect in the commit, allowing them to more easily identify and point out unrelated changes.
* How does it address the issue?
* Describe, at a high level, what was done to affect change. Introduce a red/black tree to increase search speed or
Remove <troublesome gem X>, which was causing <specific description of issue introduced by gem> are good examples.
* If your change is obvious, you may be able to omit addressing this question.
* What side effects does this change have?
* This is the most important question to answer, as it can point out problems where you are making too many changes in one commit or branch. One or two bullet points for related changes may be okay, but five or six are likely indicators of a commit that is doing too many things.

Taken from [(1)](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message)

## What should NOT be part of a commit message?

1. Things tooling already provides
2. The files you have changed
3. The precise change you have made (changed font-size)

Thanks, I can see that with git diff. But why? What does this patch help with?

# References and more info links
(1) [Tips to write a better commit message](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message):  Nicely writeup on the style a commit message. This page is basically a rip-off.

(2) [A Note About Git Commit Messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html): The one blog post that most of all following standards is based upon.

(3) [Github guidelines to contributing](http://git.kernel.org/cgit/git/git.git/tree/Documentation/SubmittingPatches?id=HEAD)

(4) [How to Write a Git Commit Message](http://chris.beams.io/posts/git-commit/): A very good read on the topic. Nicely written and to the point. Just ignore all the Github stuff.


(5) [Programmers Are Writers](http://c2.com/cgi/wiki?ProgrammersAreWriters): On the importance of a good writing skills for programmers (file under "aim high").