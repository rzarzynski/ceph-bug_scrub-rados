**Teuthology priority: P3** (6 of 6 in the 12-09 batch of fixes for frequent RADOS failures; P1 = fails a job in most runs, P2 = in a few runs, P3 = helps triage). Fixes no failure itself: it makes the status-124 timeouts in 12 of the last 37 runs report the real cause. Merge after #74138.





<!--
  - Please give your pull request a title like

      [component]: [short description]

  - Please use this format for each git commit message:

      [component]: [short description]

      [A longer multiline description]

      Fixes: [ticket URL on tracker.ceph.com, create one if necessary]
      Signed-off-by: [Your Name] <[your email]>

    For examples, use "git log".
-->

When the daemon watchdog barks, it sends SIGTERM to every daemon, monitors included, and only then tells the thrashers and watched processes why. A task that runs a `ceph` command in the meantime waits for its 120 s timeout and fails with status 124, and that becomes the job's failure reason. Examples are rados.py's wait_for_clean and a thrasher's next action. The real cause (the bark) is visible only by reading teuthology.log.

In the RADOS main runs from 11-10 to 12-07, 12 of 37 runs have at least one such job. In the four checked, the hidden causes were:
- an OSD crash in `ceph_assert(m)` in get_all_avail_shards (https://tracker.ceph.com/issues/83357);
- a BlueStore abort;
- a failed OSD;
- the thrasher's "check for active or peered" (https://tracker.ceph.com/issues/76298).

The watchdog now records the bark reason as the job's failure reason as soon as it barks, unless an earlier failure has already set one.

Fixes: https://tracker.ceph.com/issues/84251

This branch is stacked on #74138, which adds qa/tasks/tests/test_daemonwatchdog.py. Please review only the last commit; I will rebase once #74138 merges.

Testing:
- New unit tests in qa/tasks/tests/test_daemonwatchdog.py:
  - test_bark_is_the_failure_reason fails without the fix (`None == 'The WatchDog barked due to Daemon ceph.osd.0 has failed'`) and passes with it.
  - test_bark_keeps_an_earlier_failure_reason passes both ways.
- Teuthology, with one job per suite branch: rados/singleton-nomsgr all/version-number-sanity, plus an extra yaml. The yaml kills one OSD with SIGKILL, sets watchdog daemon_timeout to 10 s, and then runs `timeout 120 ceph status`.
  - main: failure_reason `Command failed on trial153 with status 124: ... timeout 120 ceph status` (https://pulpito.ceph.com/aainscow-2026-12-08_14:00:01-rados:singleton-nomsgr-main-distro-default-trial/835206/)
  - this branch: failure_reason `The WatchDog barked due to Daemon ceph.osd.0 has failed` (https://pulpito.ceph.com/aainscow-2026-12-08_14:00:09-rados:singleton-nomsgr-main-distro-default-trial/835209/)
- The same change ran in 6 rados/thrash-erasure-code minsize_recovery jobs (https://pulpito.ceph.com/aainscow-2026-12-08_13:58:21-rados:thrash-erasure-code-main-distro-default-trial/). Five passed.
  - Job 835198 hit https://tracker.ceph.com/issues/76298.
  - Its failure_reason is `The WatchDog barked due to Thrasher OSDThrasher threw exception 'check for active or peered' reached maximum tries (5) after waiting for 125 seconds`. Without this change the same failure is reported as a status 124 `ceph` timeout.


## Contribution Guidelines
- To sign and title your commits, please refer to [Submitting Patches to Ceph](https://github.com/ceph/ceph/blob/main/SubmittingPatches.rst).

- If you are submitting a fix for a stable branch (e.g. "quincy"), please refer to [Submitting Patches to Ceph - Backports](https://github.com/ceph/ceph/blob/master/SubmittingPatches-backports.rst) for the proper workflow.

- When filling out the below checklist, you may click boxes directly in the GitHub web UI.  When entering or editing the entire PR message in the GitHub web UI editor, you may also select a checklist item by adding an `x` between the brackets: `[x]`.  Spaces and capitalization matter when checking off items this way.

## Checklist
- Tracker (select at least one)
  - [x] References tracker ticket
  - [ ] Very recent bug; references commit where it was introduced
  - [ ] New feature (ticket optional)
  - [ ] Doc update (no ticket needed)
  - [ ] Code cleanup (no ticket needed)
- Component impact
  - [ ] Affects [Dashboard](https://tracker.ceph.com/projects/dashboard/issues/new), opened tracker ticket
  - [ ] Affects [Orchestrator](https://tracker.ceph.com/projects/orchestrator/issues/new), opened tracker ticket
  - [x] No impact that needs to be tracked
- Documentation (select at least one)
  - [ ] Updates relevant documentation
  - [x] No doc update is appropriate
- Tests (select at least one)
  - [x] Includes [unit test(s)](https://docs.ceph.com/en/latest/dev/developer_guide/tests-unit-tests/)
  - [ ] Includes [integration test(s)](https://docs.ceph.com/en/latest/dev/developer_guide/testing_integration_tests/)
  - [x] Includes bug reproducer
  - [ ] No tests

<details>
<summary>Show available Jenkins commands</summary>

- `jenkins test classic perf` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-perf-classic/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-perf-pull-requests/config/definitions/ceph-perf-pull-requests.yml)
- `jenkins test crimson perf` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-perf-crimson/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-perf-pull-requests/config/definitions/ceph-perf-pull-requests.yml)
- `jenkins test signed` [Jenkins Job](https://jenkins.ceph.com/job/ceph-pr-commits/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-pr-commits/config/definitions/ceph-pr-commits.yml)
- `jenkins test make check` [Jenkins Job](https://jenkins.ceph.com/job/ceph-pull-requests/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-pull-requests/config/definitions/ceph-pull-requests.yml)
- `jenkins test make check arm64` [Jenkins Job](https://jenkins.ceph.com/job/ceph-pull-requests-arm64/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-pull-requests-arm64/config/definitions/ceph-pull-requests-arm64.yml)
- `jenkins test submodules` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-pr-submodules/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-pr-submodules/config/definitions/ceph-pr-commits.yml)
- `jenkins test dashboard` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-dashboard-pull-requests/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-dashboard-pull-requests/config/definitions/ceph-dashboard-pull-requests.yml)
- `jenkins test dashboard cephadm` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-dashboard-cephadm-e2e/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-dashboard-cephadm-e2e/config/definitions/ceph-dashboard-cephadm-e2e.yml)
- `jenkins test api` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-api/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-pr-api/config/definitions/ceph-pr-api.yml)
- `jenkins test docs` [ReadTheDocs](https://readthedocs.org/projects/ceph/) | [Github Workflow Definition](https://github.com/ceph/ceph/blob/main/.readthedocs.yml)
- `jenkins test ceph-volume all` [Jenkins Jobs](https://jenkins.ceph.com/view/ceph-volume%20PR/) | [Jenkins Jobs Definition](https://github.com/ceph/ceph-build/blob/main/ceph-volume-cephadm-prs/config/definitions/ceph-volume-pr.yml)
- `jenkins test windows` [Jenkins Job](https://jenkins.ceph.com/job/ceph-windows-pull-requests/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-windows-pull-requests/config/definitions/ceph-windows-pull-requests.yml)
- `jenkins test rook e2e` [Jenkins Job](https://jenkins.ceph.com/view/all/job/ceph-orchestrator-rook-e2e/) | [Jenkins Job Definition](https://github.com/ceph/ceph-build/blob/main/ceph-rook-e2e/config/definitions/ceph-orchestrator-rook-e2e.yml)

You must only issue one Jenkins command per-comment. Jenkins does not understand
comments with more than one command.
</details>

🤖 Raised by [Claude Code](https://claude.com/claude-code).
