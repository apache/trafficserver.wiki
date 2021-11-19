# Introduction
GoDaddy has generously contributed a set of hosts on which we can run CI. The CI runs on a per-PR basis as well as on per-branch basis as changes get merged into those branches. The CI is implemented using Jenkins. This page documents how contributors to Traffic Server can interact with the CI system.

# CI for a PR

## PR View
When a contributor files an Apache Traffic Server PR, Github is configured via a [web hook](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks) to send a POST request to the Jenkins controller. The controller then kicks off a pipeline job which starts the jobs associated with CI. The status of those jobs are communicated back to Github as they run and complete. The CI results are displayed in Github's PR page with something that looks like this:

![PR_CI_view](images/ci/screenshots/PR_Job_List_Annotated.png)

For Github PRs, the CI will run the jobs in two stages:

1. Docs, RAT, clang-format
1. OS builds, clang-analyzer, autests

The first phase runs quickly and functions as a sanity check on basic aspects of the patch. The second phase only runs if the first phase completes successfully.

The Jenkins Pipeline job that runs the various jobs associated with testing the PR (docs, RAT, autest, etc.), is very thin in Jenkins. The majority of the configuration for the job is checked in as Pipeline (Groovy) scripts and can be found at [apache/trafficserver-ci](https://github.com/apache/trafficserver-ci/tree/main/jenkins/github).

## Viewing PR CI Job Details

If the CI is failing and you would like to view the details of the failed job, follow the "Details" link on the right side of the Github CI widget (see the image above). Following that link will take you to the Pipeline job for your PR. You can then follow the links from the main page of that Pipeline job for all completed jobs:

![PipelineView](images/ci/screenshots/Details_View_Annotated.png)

Only jobs that have completed will show up on the main page of the Pipeline job. To view running jobs, click on the "Console Output" link on the sidebar of the Pipeline job. Scroll to the running build of interest and click on that link to access the running job. The following image demonstrates accessing the running autest job from the Console Output of a PR:

![PipelineConsoleOutput](images/ci/screenshots/ Details_Console_Annotated.png)

# Volunteers

The following people developed the Traffic Server CI system (listed in alphabetical order):

* Brian Neradt
* Brian Olsen
* Bryan Call
* Evan Zelkowitz
* Leif Hedstrom

# Communicating Issues

If you have suggestions or there are any issues with the CI (i.e., if CI is unresponsive or down or a test has started failing unrelated to a change in a PR), please communicate either in Slack via the `#traffic-server` channel or [file an issue](https://github.com/apache/trafficserver/issues/new) describing what is wrong.
