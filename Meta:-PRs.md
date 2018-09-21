# PR Standards of Excellence
_For PR [makers](#pr-makers), reviewers, and mergers to level up_

**NOTE:** The Github UI this describes is from 09/21/18.

## PR Makers

### [WIP] - PR early and often

PR early and often, even before your PR isn't ready to be merged. When you're first starting to work on a change, put [WIP] at the start of the PR title. [WIP] PRs won't be reviewed or merged, but it gives us access to the progress you've made (in case you get hit by a bus).

When you're ready for your PR to be reviewed and judged, remove the [WIP] from the title and ask for reviewers.

### Ask for reviewers

If you're a [collaborator](https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/) and your ready for your PR to be judged, make sure you're in the 'Conversation' tab and look in the right column of the PR at the top. You should see 'Reviewers' there. Click on the gear icon to add **at least two reviewers** to your PR. Right now (09/21/18), @ethanbb, @wacii, @knod, and @pporfilio are all good bets. Only collaborators can be reviewers.

**NOTE:** We're all volunteers and reviews might take a while to come in. If we take too long, do feel free to ping us with a comment in the PR or a message on Slack.

### Connect your work to issues (automatically)

If your PR doesn't completely solve an existing issue, but is about that issue (or about a different PR), put **EXACTLY** '#' and then the issue or PR number in the title somewhere. For example: `Begins the final stages of humanity's evolution - issue #149003`. **REMEMBER THE '#'.** Github will automatically put a note in the issue or other PR that this PR is related to the issue or other PR.

If your PR finishes an issue, put **EXACTLY** 'Fixes #' and then the issue's number in the title somewhere. For example: `Fixes ##149004 Triggers the singularity to save humanity from what it has become`. **REMEMBER THE '#'.** If your PR is merged, Github will automatically close the issue and put a note that this PR did it.

You can do it even after you've turned in the PR by editing the title and adding it in, but it has to be done before the PR is merged.

### Connect your work to issues (manually)

If you forget to do it from the PR title and the PR has been closed (merged or turned down), editing the title won't fix it. Please go to the issue that your PR works on and put your PR's commit number in the comments of the issue. You can find your commit number at the bottom of the page of the merged PR, which is in the closed PRs. If it closes the issue, please say so and then close the issue.

### Labels and Projects

If you're a [collaborator](https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/), it'd be great if you could add labels to the PR, or show that this PR is related to an ongoing ['project'](https://github.com/codeforboston/cliff-effects/projects) in the repo. It can help us see the big picture of what's been going on in the project. In the column on the right, click on the gear icons for 'Labels' and 'Projects' and see if there's anything that seems related to what your PR is doing.