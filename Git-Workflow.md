---------------- UNDER CONSTRUCTION ----------------


## To Get Started

1. Fork the Budget Squad repository by clicking the Fork button at https://github.com/coaching-team/budget-squad and saving the fork to your own GitHub account.
2. Clone the forked repository on your GitHub account to your computer
```
git clone YOUR-FORKED-REPO-URL
```
3. Set up the remote upstream to the original repository (not the forked version) so you can pull from the original repository and push to the forked repository
```
git remote add upstream https://github.com/coaching-team/budget-squad.git
```
You can check that this worked by running
```
git remote -v
```
And you should get something like this:
```
origin          https://github.com/your-github-account/budget-squad.git (fetch)
origin          https://github.com/your-github-account/budget-squad.git (push)
upstream        https://github.com/coaching-team/budget-squad.git (fetch)
upstream        https://github.com/coaching-team/budget-squad.git (push)
```

## When You're Working on a Task

TO ADD: Make sure your forked repository is up to date

1. Create a branch in your forked repository using the checkout command with the -b flag to create a new branch. Your branch name should have the task key at the beginning then 1-10 words to describe the task. If it's a bug fix, the first word should be bug.
```
git checkout -b BUD-5-bug-broken-links
```
2. Work on the task
3. Commit frequently, whenever you finish a small piece. Your commit message should start with the task key and briefly describe what you did.
```
git add .
git commit -m "BUD-5 fixed broken home link"
```
4. Push each commit to your branch on your forked repository
```
git push origin BUD-5-bug-broken-links
```
> (If you use the `-u` flag you don't have to put in `origin BUD-5-bug-broken-links` in later pushes while working on this task)

5. When you are finished, go to your forked repository page on GitHub and click the "Compare & pull request" button.
6. Give a clear pull request description that includes any relevant details needed by the person reviewing the pull request to understand your changes. Some examples of what to include: 
    * The purpose of the code change, ex: "This fixes broken links in the footer"
    * For bugs, what caused the bug, ex: "The links were broken because the location of the pages changed"
    * Reference any related tasks with the task key, ex: "The header links were also broken and were fixed in BUD-4"
    * Explain your approach, ex: "Rather than just change it, I used dynamic generation so it won't break again"
    * Explain anything that needs clarification, ex: "I had to change the links from <button> to <a> for the dynamic generation"
7. Wait for the pull request to be reviewed
8. If the review asks for any changes, make the changes on your branch on your forked repository, commit and push them
9. When the reviewer accepts your change, the changes will be merged into the main branch on the original repository
10. Go back to the main branch and delete the branch for that task
```
git checkout main
git branch -d BUD-5-bug-broken-links
```