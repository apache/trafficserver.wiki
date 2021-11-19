# Introduction
GoDaddy has generously contributed a set of hosts on which we can run CI. The CI runs on a per-PR basis as well as on per-branch basis as changes get merged into those branches. The CI is implemented using Jenkins. This page documents how contributors to Traffic Server can interact with the CI system.

# CI for a PR

## PR View
When a contributor submits an Apache Traffic Server PR, Github is configured via a [web hook](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks) to send a POST request to the Jenkins controller. The controller then kicks off a pipeline job which starts the jobs associated with CI for that PR. The status of those jobs are communicated back to Github as they run and complete. The CI results are displayed in Github's PR page with something that looks like this:

![PR_CI_view](images/ci/screenshots/PR_Job_List_Annotated.png)

For Github PRs, the CI will run the jobs in two stages:

1. Docs, RAT, clang-format
1. OS builds, clang-analyzer, autests

The first stage runs quickly and functions as a sanity check on basic aspects of the patch. The second stage only runs if the first stage completes successfully.

The Jenkins Pipeline job that runs the various jobs associated with testing the PR (docs, RAT, autest, etc.), has a very think Jenkins configuration. The majority of the configuration for Traffic Server's PR CI jobs is checked in as Pipeline (Groovy) scripts and can be found at [apache/trafficserver-ci](https://github.com/apache/trafficserver-ci/tree/main/jenkins/github).

## Viewing PR CI Build Details

If the CI is failing and you would like to view the details of a failed job, follow the "Details" link on the right side of the Github CI widget (see the image above). Following that link will take you to the Pipeline job for your PR. You can then follow the links from the main page of that Pipeline job for all completed jobs:

![PipelineView](images/ci/screenshots/Details_View_Annotated.png)

Only jobs that have completed will show up on the main page of the Pipeline job. To view running jobs, click on the "Console Output" link on the sidebar of the Pipeline job. Scroll to the running build of interest and click on that link to access the running build. The following image demonstrates accessing the running autest build from the Console Output of a PR:

![PipelineConsoleOutput](images/ci/screenshots/Details_Console_Annotated.png)

## Accessing Build Artifacts

Various jobs produce build artifacts that can be helpful when reviewing a PR or troubleshooting something that has gone wrong with the CI for the PR. This section describes how to view a variety of such artifacts.

### AuTest Sandbox

If the autest CI job for a PR has failed, you'll want to first look at the Console Output for that failed autest build. To navigate to the failed autest build from your Github PR, see the previous section on viewing CI builds. Once you are at the failed CI job, you can view the autest output and its failure messages by following the Console Output link in the side bar. The AuTest sandbox, which has the output of the various processes that make up the failed test and the ATS configuration, can be found by following the "Build Artifacts" link on the autest build page. It will look something like this:

[AuTest Build Artifacts](images/ci/screenshots/failed_autest_job_annotated.png)

# Volunteers

The following people developed the Traffic Server CI system (listed in alphabetical order):

* Brian Neradt
* Brian Olsen
* Bryan Call
* Evan Zelkowitz
* Leif Hedstrom

# Communicating Issues

If you have suggestions or there are any issues with the CI (i.e., if CI is unresponsive or down or a test has started failing unrelated to a change in a PR), please communicate either in Slack via the `#traffic-server` channel or [file an issue](https://github.com/apache/trafficserver/issues/new) describing what is wrong.
