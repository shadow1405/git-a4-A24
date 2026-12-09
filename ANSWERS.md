\# Assignment 4 – Remote Collaboration



\*\*Student ID:\*\* A24



\### 1. Difference between git fetch and git pull



\- `git fetch` downloads changes from the remote repository without merging them into the current branch.

\- `git pull` downloads and merges remote changes into the current branch.



We used `git fetch` first to inspect the teammate's changes before merging them.



\### 2. Rejected push error and explanation



\*\*Error message:\*\*

```text

! \[rejected] main -> main (fetch first)

error: failed to push some refs

Updates were rejected because the remote contains work that you do not have locally.

```



GitHub rejected the push because the remote repository had new commits that were missing locally.



Using `git push --force` is a bad team practice because it can overwrite other people's commits and remove shared work.



\### 3. Difference between origin and origin/main



\- `origin` is the name of the remote repository.

\- `origin/main` is the remote-tracking branch that represents the main branch on the remote repository.

\- `git push -u` sets the upstream tracking relationship between the local branch and its remote branch.



\### 4. Lightweight tag vs annotated tag



\- A lightweight tag is a simple pointer to a commit.

\- An annotated tag contains additional information such as the tagger, date and message.



Annotated tags are better for official releases because they store release information.



\### 5. Two reasons to use Pull Requests



1\. Pull Requests allow team members to review code and suggest improvements before merging.

2\. They help maintain code quality and prevent unwanted changes from directly entering the main branch.

