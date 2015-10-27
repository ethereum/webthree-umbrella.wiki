We are using Jenkins as our Continuous Integration (CI) system located [here](http://52.28.164.97/).


##Pull Requests

Opening a Pull Request towards any of our repositories will initiate a PR build in Jenkins. 


### Pull Requests with no cross-repo dependencies

If your PR only needs the develop branch of all other projects in order to build then all you need to do is open a PR against the repository you are working on.

### Pull Requests with cross-repo dependencies

If on the other hand your changes need at least 1 other project to be in a branch other than develop then you need to let Jenkins know about that. The way we can do that is by specifying the dependencies in the description of the PR.


```
DEPENDS:
{"libweb3core":"crossrepo_testing_branch",
"webthree":"branchthatdoesnotexistandshoulddefaulttodevelop"}
```