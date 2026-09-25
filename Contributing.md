# Contributing

All contributions to Apache Traffic Server are made via GitHub Pull Requests. This page explains the workflow for submitting code, filing issues, and working with the community.

## Filing Issues

- **Bug reports and feature requests:** File a [GitHub Issue](https://github.com/apache/trafficserver/issues/new).
- Describe the problem clearly, including platform, ATS version, and steps to reproduce.
- If you already have code, you can skip the issue and go straight to a PR (see below).
- An issue is **not required** to submit a PR, but if one exists, reference it.

### Writing a Useful Bug Report

Search the [open issues](https://github.com/apache/trafficserver/issues) first, and if you can,
reproduce the problem on the latest release or on `master`. Then include:

- The ATS version (`traffic_server -V`) and how it was built (package, or the CMake preset and
  options you used)
- The platform: OS and version, architecture, and compiler
- Every setting you changed from the defaults, especially in `records.yaml`, `remap.config`,
  and any plugins you load
- Steps to reproduce, as small as you can make them

**Behavior bugs** (ATS runs but does the wrong thing): give the full client request and the origin
response headers, what you expected, and what ATS actually did. Debug output for the relevant tags
helps a lot; see
[Debug Tags](https://docs.trafficserver.apache.org/en/latest/developer-guide/debugging/debug-tags.en.html).

**Crashes:** include a backtrace of every thread.

- On Linux builds with libunwind (`traffic_layout info` shows `TS_USE_REMOTE_UNWINDING` as 1),
  `traffic_crashlog` writes a report to the log directory as `crash-YYYY-MM-DD-HHMMSS.log`, normally
  with backtraces for all threads. Attach that file. Other builds write no crash log, so use a core
  file instead.
- To get a core file, leave `proxy.config.core_limit` at its default of `-1` and point
  `kernel.core_pattern` at a directory ATS can write to. If `systemd-coredump` or ABRT owns
  `core_pattern`, collect the core with `coredumpctl` or ABRT instead.
- If you have a core file, run `thread apply all bt full` in gdb and attach the output. For
  optimized builds, rebuilding with a `Debug` build (for example the `dev` CMake preset) makes the
  backtrace far more useful.
- If you run ATS under gdb yourself, first tell gdb `handle SIGPIPE nostop noprint pass`, or it
  will stop on SIGPIPE from normal socket writes, which is not a crash.
- Demangle C++ symbols (`c++filt`) before pasting, so traces can be searched and compared.
- Memory errors are easiest to pin down with an ASAN build (the `dev-asan` CMake preset).

See [Debug Builds](https://docs.trafficserver.apache.org/en/latest/developer-guide/debugging/debug-builds.en.html)
for more.

Found a security issue? Do not file a public issue. Follow
[SECURITY.md](https://github.com/apache/trafficserver/blob/master/SECURITY.md), which uses the
[ASF vulnerability reporting process](https://apache.org/security/#reporting-a-vulnerability).

### Migrating from Jira

The project previously used Jira for issue tracking. If you encounter an old Jira ticket that's still relevant, create a GitHub Issue with the relevant information and request the Jira ticket be closed.

## Pull Request Workflow

### Branching

1. Fork the repository on GitHub.
2. **Always branch from `master`** unless you are submitting a backport.
3. Keep your branch up to date with `master` before submitting.

### Writing a Good PR Description

- Make the subject line short (< 50 characters) but descriptive.
- If there's no existing issue, explain the problem in the PR description.
- Reference any related issues: "Fixes #1234" or "Related to #5678".

### Formatting Your Code

**Always format your code before submitting.** CI will reject improperly formatted code.

```bash
cmake --build build --target format
```

See [[Coding Style]] for the full style guide.

### Labels and Milestones

Set the appropriate metadata on your PR:

- **Milestone** — the target release version
- **Labels** — categorize the change (bug, enhancement, etc.)
- **Assignees** — assign yourself
- **Reviewers** — request specific reviewers if you know who should look at it

### Work-in-Progress PRs

If your PR is not ready for review, add the **WIP** label. This signals to reviewers that the code is still in progress and shouldn't be merged.

### Backport PRs

- Add the **Backport** label.
- Target the appropriate release branch (e.g., `9.2.x`), not `master`.
- Only the Release Manager should merge backport PRs to release branches.

## Linking Issues to PRs

If your PR fixes an existing issue, include the closing keyword in the description:

```
Fixes #1234
```

GitHub will automatically close the issue when the PR is merged. If the PR is related but doesn't fully resolve the issue, use:

```
Related to #1234
```

## After Your PR is Merged

- Delete your feature branch from your fork (it's safe to do so after merge).
- If there was an associated issue, verify it was closed.

## Becoming a Committer or PMC Member

Committers and PMC members are elected by the PMC. ATS follows the default
[ASF governance](https://www.apache.org/foundation/governance/), with one project rule: the
committer vote and the PMC vote are combined. A candidate who is elected can join as a committer,
or as both a committer and a PMC member. New PMC members are added to the roster once they accept,
and the board is notified automatically (see the ASF
[PMC guide](https://www.apache.org/dev/pmc.html)).

## Communication Channels

- **Mailing list:** [dev@trafficserver.apache.org](mailto:dev@trafficserver.apache.org) — for design discussions and project decisions
- **Slack:** `#traffic-server` on [the-asf.slack.com](https://the-asf.slack.com/) — for quick questions and CI issues
- **GitHub Issues:** for bugs and feature requests

## See Also

- [[Code Review]] — What happens after you submit a PR
- [[Coding Style]] — Code standards to follow
- [[Testing]] — How to add tests for your changes
- [[Continuous Integration]] — CI checks that run on your PR
