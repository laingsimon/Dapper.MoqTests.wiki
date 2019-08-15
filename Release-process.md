The release process ultimately results in a nuget package being published on nuget.org.

Each change on each branch is build as part of continuous integration. Any changes - including merged pull requests - to master also trigger a build. master builds will build the package in a manner that can be published on nuget.org. This publish process is manual and undertaken by code owners only.

Continuous integration is setup to increment the patch number for every build. Each pull request will be reserved a patch number which will not increase with subsequent changes to the branch. For the master branch, each change will trigger an increase to the patch number.

The - manual - publication process is as follows
1. Review all changes since the last release
   - this is to ensure the quality of the codebase and to ensure no security issues are present
1. Increase the minor or major version number manually, and reset the patch number to 0
1. Rebuild the package to get a x.y.0 version number
   - a git tag should be created in the repository with the version number
1. Trigger the deployment of the package to nuget.org