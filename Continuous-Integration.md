We are using Jenkins as our Continuous Integration (CI) system located [here](http://52.28.164.97/).


## Pull Requests

Opening a Pull Request towards any of our repositories will initiate a PR build in Jenkins. 


### Pull Requests with no cross-repo dependencies

If your PR only needs the develop branch of all other projects in order to build then all you need to do is open a PR against the repository you are working on.

### Pull Requests with cross-repo dependencies

If on the other hand your changes need at least 1 other project to be in a branch other than develop then you need to let Jenkins know about that. The way we can do that is by specifying the dependencies in the description of the PR.


```
DEPENDS:
{"libweb3core":"crossrepo_testing_branch",
"webthree":"branchthatdoesnotexistandshoulddefaulttodevelop",
"webthreehelpers":"branchname",
"libethereum":"anothername",
"web3js":"yabn",
"solidity":"abranchforsolidity",
"alethzero":"alethzerobranch",
"tests":"testsbranch"
}
```

As can be seen above the way to do that is by giving at the very end of the PR desciption a `DEPENDS:` followed by a newline and then a valid json dictionary containing the repositories that should not be in develop and the branch names they should be in.

Nothing should follow that dictionary. It should be located at the end of the PR's description.

Please note that the repo names should be absent of `-` and `.` and as such the json dictionary has to contain `webthreehelpers` instead of `webthree-helpers` and `web3js` instead of `web3.js`.

Also note that it has to be valid json so all names must be properly quoted with double quotes.

The dictionary does not need to contain all repositories. Any repository not contained, is assumed to request the develop branch. If an invalid repository name is given it's ignored.

Jenkins will try to find the given branches in the fork of the repository that the user who made the PR has. So if the user who made the PR is LefterisJP and the repository is libethereum then Jenkins will try to find the PR in https://github.com/LefterisJP/libethereum. If the branch is not found there, then the repository will default to develop. Jenkins should contain sufficient output at the beginning of each build to determine what branches it uses in building. 

### Don't build a Pull Request

If you need a Pull Request to not be build just put the string `DONTBUILD` anywhere in the PR description and Jenkins will skip the PR.