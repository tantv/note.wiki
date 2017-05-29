* Open a Terminal
* cd to your project directory
* git remote add upstream <url-of-original-repository>
* git branch and verify you are on master branch
* git pull --rebase upstream master

Step #5 will fetch all new commits of the "original" repository, apply them to master branch from the last merge-base, then include all of your branch's commits "on top".

Any time you need to update your fork again, simply run the command in step #5.