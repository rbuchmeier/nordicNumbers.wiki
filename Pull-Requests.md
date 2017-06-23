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
Don't really know this workflow well, but here is the idea:
- Take a careful look at all of the code. If you don't understand some of it, speak up. It's possible there is a bug, or poor coding conventions, or just useful knowledge to be gained by either party. (Feel free to review the code by using `git checkout <name_of_branch>`)
- Once you approve the PR, do not merge it yourself, let the person who started the PR merge.