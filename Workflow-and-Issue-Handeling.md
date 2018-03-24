# Workflow and Issue Handeling
Here I want to take the opportunity to briefly go over the Workflow process.

## 1. Open up an Issue (optional step)
Naturally issues are revealed or become clear when working or designing the project.
If you think an issue should be created, just create one 😄!

## 2. Make an Issue  - _ready for dev_
You probably want to get to work instantly and all these nice issues in the TODO column look at you.
Thats perfect just pick one thats sounds right to you and see if the specs are enough so you exactly know what to do and whats the scope of the issue. If thats the case put the label "ready for dev" on it now anyone can safely take the ticket...most likely you are going to take it yourself, still please put the label on it so others know you have checked the issues description and done this step.

## 3. In Progress State
You got your issue and want to start working.
First assign yourself to the ticket so others know you are going to work on it.
Please open an git management tool of your choice ( or use Github website ) to create a branch and name it similar to your issue. Your work should happen on that branch, don't forget to branch from "master" and to put your issue into the state "in Progress".

## 4. Ready for Review
You completed your work, the issue is solved.
Now if your issue was solved fast just open up a PR with target master, if lots happened on master you should probably rebase your branch onto the top of our master branch. "git rebase origin/master" , if you want to get fancy you can squash commits that are to little... but you don't have to show off your git skills here.
You figure your branch is ready to be merged, now change the issue state from "in progress" to "Ready for Review" and unassign yourself from it, as far as development goes now you can take on new issues or start reviewing others.

## 5. Review process
You feel like reviewing, super 👍.
Just take a look at the Ready for Review column and take a issue you like, assign it to yourself and put it's state to in Review.
You actual task now is to review the changes that would be merged into the master by this commit. Check if the issue described in the ticket is solved. For this purpose you should check out the dedicated branch and build locally than test out the functionality. If you decide this is not only correct but also of a code quality that is suitable for our project approve the pr and feel free to merge the issue into master. Don't forget to unassign yourself from the issue and move it to Done.
If though you see things you are at least concerned about comment on them and move the ticket back to TODO also assign it to the person who implemented the changes. Don't forget to mark the PR as needs work.

## 6. Bounced Issues
If you see tickets assigned to you in the TODO column it's either because its pretty obvious your the only one capable to solve the issue or (more likely) the issue came back from review and is not ok to be merged.
Take the issue and move it to in Progress, look at the PR (comments should tell you what caused the PR to be rejected). Solve the commented problems and push the new changes to your branch, the PR will be updated. If you think your changes are sufficient to solve all commented problems move the issue to in Review and assign it to the member that rejected your PR before.