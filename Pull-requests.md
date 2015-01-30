Follow those steps to participate in the development:

* Create a branch of you name based on master
* Checkout this branch

You have commited code, not yet pushed, do that:
* git stash -u
* git pull --rebase origin master
* Fix conflicts if needed
* git stash pop
* Fix conflicts if needed
* Commit / Push
* Start pull request

You have to rebase your already pushed code to master:
* Make sure you have no pending modifications, else stash them
* git pull --rebase origin master
* Fix conflicts if needed
* Commit / Push if needed
* Update pull request