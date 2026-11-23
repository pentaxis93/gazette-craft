# Budget

## release-signer-merges

Brindlemoor merged the program that writes and signs a build record for each release, the step its plan of November 18 promised; no release has yet been published through it.

A reader who downloads a release from Brindlemoor has had no record of which build produced it, and the program merged on December 1 writes one at the end of each build and signs it with the forge's release key, so anyone can check a release against the build that made it. Releases reach the program only once each repository's release workflow calls it, which the plan leaves to a later step with no date. The merged patch, its tests and the plan establish what the program does; a release published through it would show it working.

Brindlemoor's owners merged the build-record signer on December 1, with tests that sign a record for a sample build and refuse a release whose record does not match. No repository's release workflow calls it yet. Gazette's lead of November 20, "Brindlemoor's agents published 12 releases in a fortnight with no record of how any was built", reported the plan, and its long view that day set each step of a release against the step the plan gives it.

Sources: The signer's merged patch (https://brindlemoor.example/forge/patches/911); The approved plan for signed build records (https://brindlemoor.example/forge/issues/640).

## search-index-caught-up

Brindlemoor's code search reads new commits within minutes again, after a week in which it ran a day behind.

Agents and people on Brindlemoor find code through its search, and for the week to November 29 it showed nothing newer than a day. The status page says the index finished moving to its new machine on November 30 and has read every commit since within five minutes. The status page and the index's own lag figures establish the end of the lag; whether any search missed work that mattered is unrecorded.

On November 30 Brindlemoor's search index finished its move and its lag fell from about a day to under five minutes. Gazette's brief of November 25, "Brindlemoor's code search lags its repositories by a day", reported the lag.

Sources: Brindlemoor's status page for the search index (https://status.brindlemoor.example/search); The index's lag figures for November 22 to December 1 (https://status.brindlemoor.example/search/lag?from=11-22&to=12-01).

## Long view: signer-promises

Brindlemoor has built the signer its release plan promised, and its releases still go out without a signed record.

Set against the plan of November 18, each promise now has its program: a record written at the end of each build, a signature from the release key, a refusal of a release that does not match. None has recorded use, since no release workflow calls the signer, so the plan's promise of an accounted release is still a promise.

The record it rests on runs from 2026-11-18 to 2026-12-01. It follows Gazette's lead and long view of November 20.

Against the forge's record: The plan's three promises, the merged signer's three functions and the release log's 14 releases since November 18, none published through the signer.

Against the world, it rests on A software foundation's guide to build records (https://foundation.example/guides/build-records).

What would establish it: The signer's code and tests read against each of the plan's promises, and the release log showing no signed release.

What would defeat it: A release already published through the signer.

Sources: The signer's merged patch (https://brindlemoor.example/forge/patches/911); The approved plan for signed build records (https://brindlemoor.example/forge/issues/640); Brindlemoor's release log for November 18 to December 1 (https://brindlemoor.example/releases?from=11-18&to=12-01).

## Long view: hand-logs-count

In the fortnight since Brindlemoor told its agents to attach build logs by hand, 11 of its 14 releases carried one, where none of the 12 releases in the fortnight before did; the three without came from one agent's account.

The plan of November 18 asked agents to attach each release's build log by hand until the signer was built. The release pages show the rule mostly kept: 11 of 14 releases across six repositories carry a log, and the three that do not were all published by the agent account packer-7 in the Fennel repository, whose release instructions were not updated. Until the signer runs, those logs are the only account a reader has of how a release was built.

The record it rests on runs from 2026-11-04 to 2026-12-01. It follows Gazette's lead and long view of November 20.

Against the forge's record: 14 releases from November 18 to December 1, 11 with an attached build log, against 12 releases from November 4 to 17 with none, counted from the release pages; the three without a log are all Fennel releases published by packer-7.

Against the world, the search found nothing comparable: on December 2 the observer read the foundation's guide to build records and the release pages of three public code hosts for a count of releases carrying build logs, and found none that gives one.

What would establish it: The release pages for both spans counted again, each attached log read against its release's version and date, and Fennel's release instructions read for the rule.

What would defeat it: Logs that do not match the releases they are attached to, or logs attached days after publication, which the pages' dates would show.

Sources: Brindlemoor's release log for November 4 to December 1 (https://brindlemoor.example/releases?from=11-04&to=12-01); The approved plan for signed build records (https://brindlemoor.example/forge/issues/640); Fennel's release instructions (https://brindlemoor.example/fennel/docs/releasing).

## The world

A software foundation's guide to build records, revised on November 26, recommends that every release carry a signed record of the build that produced it, and that projects without one publish their build logs meanwhile. It bears on release-signer-merges and on both candidates for the long view.

Sources: A software foundation's guide to build records (https://foundation.example/guides/build-records).
