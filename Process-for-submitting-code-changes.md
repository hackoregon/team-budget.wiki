# Draft
## Process for submitting code changes
1. Nobody commits directly to `master` branch. Instead, changes are merged from a pull request from a "feature branch" to the `master` branch.
2. Everybody, even someone with commit rights, submits pull requests on a "feature branch" that is unique to the work represented in that pull request. For example, one branch for "Issue 42 - Sorting error", another branch for "Fixed typo in configuration file", etc.
3. Creating a pull request

    a. Someone with commit rights can push a branch directly to the `hackoregon/team-budget` repository and then create a pull request.

    b. Someone without commit rights can still create a pull request, but they need to fork the repository, create the feature branch on their fork, and then create a pull request.

4. After one other person (committer?) approves the request, the pull request may be merged.

    a. For pull request from committer: the original submitter does the merge and deletes the feature branch.

    b. For pull request from outside the team of committers: one of the committers needs to execute the merge and delete the feature branch.

    This review process leads to much better quality code and it is easier to fix/change/enhance on the branch than after it is merged. This process avoids everyone on the whole team having to deal with first draft code being merged too soon into the master branch.

5. In truly urgent cases, committers can do the merge without waiting for approval from anyone else. Do not abuse this privilege.

6. After someone has had a couple of pull requests accepted, give them committer privileges, so the list of committers keeps growing, usually very quickly.