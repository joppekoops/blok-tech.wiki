# Version Control
This is an explanation on how I version control my application. How I use branches and how to commit.

## Branches
- The **Main Branch** is only used for a version that is definitely working. Only merge to ```main``` from ```testing```.

- The **Testing Branch** is where new features are integrated and tested before they get merged with the main branch.

- If you are working on a **new feature**, you need to create a new branch for that feature, naming it ```features/[feature_name]```

- If you are fixing an **issue**, you need to create a new branch for that issue, naming it ```issues/[issue_id]```

- If you are experimenting with something new, that won't be used for sure, you can create a branch called ```experimental/[experiment_name]```

After a new feature is done, or an issue is solved, they can be merged with the testing branch. When the version in the testing branch is 100% working, it can be merged with the main branch.  
  
  
## Committing
- Individual commits need to be simple. Only change the code step by step. Don't commit a lot of different changes in one commit.
- Commit messages should have at least a summary and if necessary a longer description.
- Commit messages should have correct English spelling and grammar.  
  
  
## How I use git
I use git in the terminal. When I need to write a commit message, it will open my text editor Sublime text. As soon as I close the text editor, the commit message will be saved.

I have also tried using Sublime merge, but I could not get it to connect with Github.

To connect to Github I use SSH.
