In short, this site is being developed with standard html, css, and javascript (jQuery) on the frontend, PHP on the backend, and a MySQL database.

* [[Getting Started|Getting-Started]]
* [[Environment Setup|Environment-Setup]]
* [[Style Guide|Style-Guide]]

## Our git process
On the repo, all PRs go to the dev branch.
1. Make sure your local branch is up to date by doing a `git pull`.
2. Make a new branch with the issue number. `git checkout -b #-description`
3. Develop on that branch.
4. Push your local branch up to the repo with `git push -u origin <branch-name>`.
5. On GitHub, make a PR for your branch and request reviews from at least 2 other team members.
6. Fix any defects or make changes suggested in PR.  
    * On subsequent pushes, just use `git push`.
    * Do not merge your own PR. The second team member to review and approve the PR will do the merge.
7. Switch back to your local dev branch, as to not develop on top of a PR that hasn't been merged into the remote repo.