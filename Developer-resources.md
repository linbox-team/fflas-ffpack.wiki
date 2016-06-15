# Development workflow

We would like to follow the [Feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

In short, the idea is to keep using a centralized repository at [linbox-team/fflas-ffpack](https://github.com/linbox-team/fflas-ffpack), but having all developpment (except trivial bug fixes) done in dedicated feature branches. This will allow to
* keep the master branch clean and running at any time,
* encourage discussions and collaborations grouped on well defined feature topics
* use the pull request system to propose merge of ready branches, and have an automated feedback from the continuous intergration system on whether the branch merges cleanly and does not brake sanity tests.

