# Version Control
This is an explanation on how I version control my application. How I use branches and how to commit.

## Branches
- The **Main Branch** is only used for a version that is definitely working. Only merge to ```main``` from ```testing```.

- The **Testing Branch** is where new features are integrated and tested before they get merged with the main branch.

After a new feature is done, or an issue is solved, they can be committed to the testing branch. When the version in the testing branch is 100% working, it can be merged with the main branch.  
  
  
## Committing
- Individual commits need to be simple. Only change the code step by step. Don't commit a lot of different changes in one commit. Otherwise, you will get commit messages like this: 

![Wrong way to write commit message](./assets/wrong-commit.png)

- Commit messages should have at least a summary and if necessary a longer description.

- Commit messages should have correct English spelling and grammar.  
  
  
## How I use git
I use git in the command line, because I think it is the quickest way to add, commit and push. I have also tried using *Sublime Merge*, because it would be a good combination with my text editor. But I could not get *Sublime Merge* to connect with GitHub. It is also very unclear what certain buttons do.

Writing commit messages in the command line, wasn't the best experience, so I configured *Sublime* as the editor in the command line. When I need to write a commit message, it will open my text editor Sublime text. As soon as I close the text editor, the commit message will be saved.

![Writing a commit message in Sublime](./assets/commit-message.png)

To connect to GitHub, I use SSH, because I was told this was the safest and easiest method. It was a bit more work to set up, but if that makes it easier in the long run, I think it is worth it.

To merge and add pull request, I use the UI on *GitHub*, because I don't quite understand how they work. The UI makes it easier to visualize.
