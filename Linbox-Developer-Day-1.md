# Minutes of the LinBox Developer Day 1 (March 31st 2017)

# Ressources

 * The github group for LinBox ecosystem: https://github.com/linbox-team
 * Live discussion channel on slack: https://linbox.slack.com/ use preferably the channel #devday1


# Developper's best practices
Since about  a year, we experiment a new development model for the fflas-ffpack library: using the feature branch workflow. (see 
 * https://github.com/linbox-team/fflas-ffpack/wiki/Developer-resources
 * https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow ).

In brief this means that
 * commits to master branch are limited to trivial fixes (typos or on liner bug fixes)
 * each new piece of code (bug fix or feature) needs to be developped in a new branch
 * Once the branch is ready, create a pull request for it: thus inviting other developpers to review the branch

The review process include 

 * testing the branch on the reviewers machine, 
 * reading the diff of the code
 * checking the continuous integration build status

Once everything is ok, the  reviewer clicks on the "merge" button, hence merging the branch to master

 * In order to avoid bottlenecks of PRs not being reviewed, we proposed that the author of a PR could himself merge it after and embargo period of a week or two. But ideally it should not be used.
This framework is currently only implemented in fflas-ffpack for the moment. Feel free to use it in Givaro and LinBox too!

# Work in progress

 * giorgi: [fflas-ffpack #67](https://github.com/linbox-team/fflas-ffpack/issues/67) Modular<Integer> fails in DEBUG mode 
 * giorgi: [fflas-ffpack #29](https://github.com/linbox-team/fflas-ffpack/issues/29) ftrsm with Modular<Integer> (ftrsm_mp), consistently fails with small modulus (related to #27)
 * lebreton + bruno: [givaro #10](https://github.com/linbox-team/givaro/issues/10]: Harmonization in Modular...<...> (maxCardinality bounds, Compute_t, ... )
 * cdelaplace: debug of the spasm version of Linbox (sorry I have a bug with my user colour)

# Pull requests needing review

* [PR #88](https://github.com/linbox-team/fflas-ffpack/pull/88) "FFPACK documentation"
* [PR #89](https://github.com/linbox-team/fflas-ffpack/pull/89) "FTRMV" routine

# Work done

 * jgd: merged [fflas-ffpack PR #79](https://github.com/linbox-team/fflas-ffpack/pull/79): (faster triangular system solve with vector ftrsv)
 * jgd: closed [givaro #26](https://github.com/linbox-team/givaro/issues/26)
 * jgd: closed [linbox #40](https://github.com/linbox-team/linbox/issues/40)
 * cpernet : closed [givaro #40](https://github.com/linbox-team/givaro/issues/40) "fails to select optimization flags on OSX" -> cannot reproduce
 * jgd: [fflas-ffpack #3](https://github.com/linbox-team/fflas-ffpack/issues/3) Create an example directory ---> Ok created a tutorial directory with 2x2 like things.
 * jgd: fflas-ffpack other fast ftrsv missing 
 * cpernet: fix [fflas-ffpack #77](https://github.com/linbox-team/fflas-ffpack/issues/77) ->  [PR #87](https://github.com/linbox-team/fflas-ffpack/pull/87): final fast ftrsv merged
 * cpernet : merged [FFLAS-FFPACK PR #73](https://github.com/linbox-team/fflas-ffpack/pull/73):  (checkers for the determinant)
 * cpernet: fix [fflas-ffpack #84](https://github.com/linbox-team/fflas-ffpack/issues/84) test-suite for ftrmm -> [PR #86](https://github.com/linbox-team/fflas-ffpack/pull/86)
 * jgd: merged [PR #86](https://github.com/linbox-team/fflas-ffpack/pull/86): test suite for ftrmm merged
 * dlucas : first fix to [fflas-ffpack #80](https://github.com/linbox-team/fflas-ffpack/issues/80) about documentation improvement -> [PR #88](https://github.com/linbox-team/fflas-ffpack/pull/88)
 * romain+bruno: First pass at Givaro Modular generic implemetation  (issue [Givaro #10](https://github.com/linbox-team/givaro/issues/10)) > branch GivaroHarmonizationModular
 * cpernet: fix [fflas-ffpack #85](https://github.com/linbox-team/fflas-ffpack/issues/85) ftrmv -> [PR #89](https://github.com/linbox-team/fflas-ffpack/pull/89)