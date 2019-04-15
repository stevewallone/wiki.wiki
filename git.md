### Squash commits

git rebase -i \<SHA\>

**Example**<br>
commit log<br>
1234143 new commit<br>
3234134 new commit<br>
3423424 last commit from source branch<br>

git rebase -i 3423424

Create a new commit just after 3423424.<br>
In the commit message editor, create a title for the commit, followed by a blank line, and then a verbose commit message.
<br>
https://www.atlassian.com/git/tutorials/undoing-changes