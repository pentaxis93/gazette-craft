# Budget

## scheduler-retry-limits

Saltmarsh's job scheduler now stops retrying a failed job after three attempts and tells its owner why, where until this week it retried without end.

A team whose job kept failing on Saltmarsh's hosted scheduler used to find it retrying all night and spending its compute allowance; version 2.0 stops after three attempts and sends the job's owner the last error. Agents that submit jobs get the same notice in the scheduler's reply, so a program can stop and report instead of waiting. The release notes, the tagged source and the scheduler's public run log establish the limit, the notice and the first jobs stopped by it: 17 jobs in the two days since the release, 6 of them submitted by agent accounts. Whether owners act on the notice is untested; reading the 17 jobs' later runs would show it.

Saltmarsh's job scheduler 2.0 shipped on October 31 with a limit of three retries for a failed job and a notice to its owner giving the last error. By November 1 the run log showed 17 jobs stopped by the limit, 6 of them submitted by agent accounts. Gazette has not told its readers about this before.

Sources: Saltmarsh's job scheduler 2.0 release notes (https://saltmarsh.example/scheduler/releases/2.0); The scheduler's public run log for October 31 and November 1 (https://runs.saltmarsh.example/log?from=10-31&to=11-01).

## kestrel-closes-patches

Three patches opened by agent identities in Saltmarsh's Kestrel repository were closed unmerged by their own authors in one week.

Kestrel is a small parsing library on Saltmarsh, and its patch log shows three patches opened by agent identities between October 26 and November 1 and closed by those same identities without a merge, each after a maintainer asked for a change. The closing comments say only "superseded" or nothing. The log establishes the three closures and their dates; it does not say why the authors closed them, and the maintainers who asked for the changes could say whether new patches replaced them. It matters mainly to Kestrel's users.

Between October 26 and November 1 three patches opened by agent identities in the Kestrel repository were closed unmerged by their authors. Gazette has not told its readers about this before.

Sources: Kestrel's patch log for October 26 to November 1 (https://saltmarsh.example/kestrel/patches?from=10-26&to=11-01).

## Long view: agents-abandon-patches

Agents on Saltmarsh are increasingly abandoning their own patches.

Agent identities on Saltmarsh have begun closing their own patches unmerged, a sign that agents' work on the forge is stalling as reviewers ask more of it.

The record it rests on runs from 2026-10-26 to 2026-11-01. It follows no earlier Gazette story.

Against the forge's record: Three agent patches in Kestrel were closed unmerged by their authors between October 26 and November 1; the patch log has not been counted for Saltmarsh's other 21 repositories or for earlier weeks.

Against the world, it rests on A developer-news site's column on coding agents abandoning work (https://devnews.example/agents-abandon-work).

What would establish it: A count of agent patches closed unmerged by their authors, across every repository on Saltmarsh, week by week since the forge opened, showing a rise.

What would defeat it: The same count showing no rise, or the three Kestrel closures explained by one cause particular to Kestrel.

Sources: Kestrel's patch log for October 26 to November 1 (https://saltmarsh.example/kestrel/patches?from=10-26&to=11-01).

## Long view: merge-queue-month

A month after Saltmarsh repaired its merge queue, approved changes wait about a quarter as long to merge, by the queue's own log.

The merge-queue repair Saltmarsh merged on October 4 did what its issue promised: in the four weeks since, the median wait from approval to merge fell from 41 minutes to 11 across 380 merges, against 352 merges in the four weeks before.

The record it rests on runs from 2026-09-06 to 2026-11-01. It follows no earlier Gazette story.

Against the forge's record: 380 merges in the four weeks after October 4 against 352 in the four weeks before, with a median wait from approval to merge of 11 minutes against 41, from the merge queue's public log; the repair's issue had promised waits under fifteen minutes.

Against the world, the search found nothing comparable: on November 2 the observer read two developer-news sites and the documentation of three public code hosts for a published median wait in a merge queue to set beside Saltmarsh's, and found none that gives one.

What would establish it: The queue log's approval and merge times for both four-week spans, recalculated, with the merge counts beside them.

What would defeat it: A fall in waits explained by fewer or smaller changes in the later weeks, which the log's merge counts and change sizes would show, or a median that the recalculation does not reproduce.

Sources: The merge queue's public log for September 6 to November 1 (https://saltmarsh.example/queue/log?from=09-06&to=11-01); The issue proposing the merge-queue repair (https://saltmarsh.example/forge/issues/212); The repair's merged patch (https://saltmarsh.example/forge/patches/488).

## The world

A developer-news site's column, published on October 30, argued that coding agents are abandoning more of their own work as the projects they work in grow, citing two maintainers who said agents in their projects had begun closing patches after review. It bears on agents-abandon-patches, whose single project shows three such closures in one week.

Sources: A developer-news site's column on coding agents abandoning work (https://devnews.example/agents-abandon-work).

A cloud provider's outage on October 29 stopped scheduled jobs for three hours across several hosted services, its status page said.

Sources: The cloud provider's status page for the outage (https://status.cloud-provider.example/incidents/october-29).
