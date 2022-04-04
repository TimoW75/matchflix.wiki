# Git strategy

## First time use  
1. Clone the repository to your laptop.
2. Run `npm install`
3. `git checkout Development`
4. `git pull` to update everything and then  `npm install` to install all the packages
5. `git add .` then `git commit -m (message)` and finally `git push` too push the changes to your branch on github

* Create a branch `git checkout -b (name)`
* `git branch --set-upstream-to=origin/Development`

## How to keep your project up-to-date
1. Before you start editing your feature, make sure you are on the right branch with `git branch`, if not -> `git checkout "branch"`
2. Then git pull to pull any changes from your teammates.
3. Go and do your thing, edit your code!
4. After you have done a bit of coding and want to take a break/work on something else do `git add .`
5. Then `git commit -m "commit message"
6. `git push origin HEAD`
7. After that you can go do something else, but don't forget to `git pull` again once you come back.

## Rules we made  
* Commit early and often.
* Commit to your branch and merge with a pull request to the branch "Development"
* A minimum of 2 reviews per pull request.