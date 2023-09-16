Each release to production should be associated with a milestone. Milestones should be marked in vX.Y.Z (semver) format.

The pull request from main to release should be tagged to the same milestone. When the pull request is merged the milestone should be closed. 

The pull request from main to release should explain the changes and bug fixes being released. References to the tickets should be included in the description for tracking.

### Hot fixes
Hot fixes can be applied to the release branch directly as required. A milestone should be created as per a normal release.

Once merged to release, the release branch should be merged back to main **immediately**.

### Coverage expectation
The code coverage for the solution as a whole should not be allowed to drop below 95%. Both the react and dotnet components each should not drop below 95% either.