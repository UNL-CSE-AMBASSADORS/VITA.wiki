## Our git process
On the repo, all PRs go to the dev branch.
1. Make sure your local (dev) branch is up to date by doing a `git pull`.
2. Make a new branch with the issue number. `git checkout -b <#-description>`
3. Develop on that branch.
    * CLI Commits can be done with `git commit -m 'Descriptive message in present tense'`.
4. Push your local branch up to the repo with `git push -u origin <branch-name>`.
    * On subsequent pushes, just use `git push`.
5. On GitHub, make a PR for your branch and request reviews from at least 2 other team members.
    * Do not merge your own PR. The second team member to review and approve the PR will do the merge.
6. Fix any defects or make changes suggested in your own PR.  
7. Switch back to your local dev branch, as to not develop on top of a PR that hasn't been merged into the remote repo.

If you need to make changes on someone else's PR or branch:
  * To pull the remote branch:
    * Ensure you are on your dev branch.
    * Use `git fetch origin dev` to make your local environment aware of the changes on the repo.
    * Then use `git checkout <branch-name>`. It should recognized the remote branch.
  * Make any changes/commits as you see fit.
  * When pushing the commits back up to the repo, just use `git push`.

For additional git help: [git - the simple guide](http://rogerdudler.github.io/git-guide/)