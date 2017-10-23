# Creating a Pull Request
First, start in the command line in your project
- `git checkout -b <name_your_new_branch>`
- `git add .`
- `git commit`
- `git push origin <name_of_your_new_branch>`
Then, go to this repo on github, and click 'New Pull Request'
- Choose the base (probably master, but eventually will be develop), and the head (which is the <name_of_your_new_branch) branches.
- Write an accurate title and description, including any issues this PR (Pull Request) solves.
- Add reviewers
- Click 'Create Pull Request'

# Reviewing a Pull Request
This is a good article. [Human Code Reviews](https://mtlynch.io/human-code-reviews-1/?imm_mid=0f75d0&cmp=em-prog-na-na-newsltr_20171021).
- Click on the 'Files changed' tab
- Review the code, and be sure you understand all of it. (Feel free to review the code by using `git checkout <name_of_branch>`)
- Click 'Review changes'
- Feel free to leave a comment
- Then choose one of the following Three Options:
 - Comment: If you want to gain some more understand of the code
 - Approve: If you understand the code, and feel it is ready to be merged
 - Request Changes: You see there is something you feel may be wrong with the code.