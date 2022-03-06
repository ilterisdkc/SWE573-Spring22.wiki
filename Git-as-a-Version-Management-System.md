Git as a Version Management System

This document is created to take notes on Git commands.

Notes:

1. create a new commit with the given message:
    git commit -m "commit message"

2. copy an existing Git repository from a server to the local machine:
    git clone

3. set username and email:
    git config --global user.name "Your Name"
    git config --global user.email mail@example.com

4. delete a remote branch in Git:
    git push [remote-name] --delete [branch-name]

5. set the upstream:
     git fetch remote-name

6. pull with --rebase flag command combines a fetch and a rebase instead of merge
    git pull --rebase remote-name branch-name

7. Show the changes made in the last 3 commits:
    git diff @~3..@

