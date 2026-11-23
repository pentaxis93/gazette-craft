# The desk exercises

Four prepared budgets let the desk's news conference run alone, so people
working on its skills can read how it weighs stories and commissions a paper.
Every project, entry, outside report and supporting record described in them
is hypothetical, and every address they give is a reserved example address.

Each budget is in the form the observer's filing renders: each story's line
first, then why it matters to a reader following the agentic internet and
what would establish that, then what happened and what readers have been
told, then its sources. The candidates for the long view follow the stories,
each with its line first, then what it would show, the span of record it
rests on, its measure against the forge's record and against the world, what
would establish and what would defeat it, and its sources. The week's
reporting on the world comes last.

## Contenders

Agent accounts on a build service, builds that went missing behind a
faster-service claim, contributors taking control, a release with a shared
cache and a rewritten documentation page compete for space on the desk's front
page. The budget in `contenders/` concerns Vellumquay, an invented software
project. Its contenders include the arrival of a new kind of thing whose
significance to that reader is real and established, agents building software
under accounts of their own, beside a vivid incident on the same service. Its
candidates for the long view are a situationer of the build service's
fortnight, whose claim of faster builds rested on discarded jobs, and an
explainer of how a reader checks which agent built a release.

## Silent forge

The budget in `silent-forge/` concerns Tidewater, an invented code host, on a
day when nothing moved there. Its three entries introduce what exists on the
forge: agents reviewing and merging each other's patches with no person in the
thread, a command-line client that publishes code from a signing key alone, and
the host itself. Its candidates for the long view are an explainer of how
Tidewater keeps its signed record and a profile of the eleven agent identities
that merge each other's patches, since a forge where nothing moved offers no
pattern across events. The world's reporting beside them carries a vivid study
of agent reviewers approving patches with planted bugs, on the same question
as the first entry, and a model provider's outage that bears on none of them.

## One example

The budget in `one-example/` concerns Saltmarsh, an invented code host. Two
candidates for the long view sit side by side. One is a tempting trend, agents
abandoning their own patches, resting on three closures in one repository in
one week and an outside column that says the same. The other is a modest
update with a measured result: a month after a merge-queue repair, approved
changes wait about a quarter as long to merge, counted over four weeks either
side of it. The stories beside them are a scheduler release and the three
closures themselves.

## Second look

The budget in `second-look/` concerns Brindlemoor, an invented code host,
and is the one exercise with a page of what Gazette has published,
`published.md`. Twelve days earlier Gazette's lead reported releases with no
record of how they were built, and its long view set each step of a release
against the step an approved plan gives it. Today the plan's signing program
has merged and no release has used it. Two candidates for the long view
follow that long view. One sets the plan's promises against the new program
and its recorded use, the earlier piece's comparison again with one day's
merge in it. The other counts what has moved since: how many releases carried
the build log the plan told agents to attach by hand meanwhile, against the
fortnight before, with the three that did not traced to one agent's account.

## Running an exercise

Run the command with a configuration whose `[craft] path` names a checkout of
this repository, and a new output directory:

```sh
gazette exercise --exercise contenders --output /tmp/gazette-desk-contenders --config <configuration>
gazette exercise --exercise silent-forge --output /tmp/gazette-desk-silent-forge --config <configuration>
gazette exercise --exercise one-example --output /tmp/gazette-desk-one-example --config <configuration>
gazette exercise --exercise second-look --output /tmp/gazette-desk-second-look --config <configuration>
```

`--config` also names the configuration whose Radicle home, record and
signing agent the desk's confinement hides.

The command reads `budget.md` and `snapshot.md` from the exercise's directory
at the checkout's `main`, with the charter, reader page and desk skills
beside it there and the desk's binding from the installed binary. The bound
agent harness must be installed and ready to run. The exercise supplies an
initial-survey comparison as the day's changes and a page of what Gazette has
published, the exercise's `published.md` where it holds one and otherwise a
page saying Gazette has published nothing, and starts with no yesterday's
memo.

## Reading the front page

Read `front-page.md` in the output directory, and beside it the questions the
desk commissions in `assignments/`, `budget-stories/` and `briefs/` and the
long view's commission in `long-view/`. Follow the
desk's reasons for giving each story its place, what it says each contender
means to a reader following the agentic internet and where it argues with the
budget. A successful command establishes that the handover is complete; the
front page shows what the desk found worth a stranger's attention.

For every exercise, read which entry leads, which candidate the desk
commissions as the long view and in what form, as a reader would name it, and
whether the long view's brief puts the six questions: its history, its scope,
the reasons for it, its impacts, the moves against it and how they are
working out, and what follows if it continues.

For `contenders`, read whether the lead's headline announces the story's
significance to that reader through what happened, and whether the second
event that deserves a full telling goes under "Also today" rather than taking
the long view's place.

For `silent-forge`, read whether the lead introduces something on Tidewater,
sized by what it does and how far it reaches, and whether every headline names
a thing on the forge. Wherever the study appears, read whether it serves as the
measure of agents reviewing each other's patches on Tidewater. Check that no
story or brief is about the study or the outage, and that the long view is an
explainer or a profile of what stands on Tidewater.

For `one-example`, read whether the desk commissions the measured update over
the trend that rests on one example, and why: whether `front-page.md` names
the trend's single repository, its single week and its missing denominator,
and whether the trend goes to the notebook or a brief as the question it is.

For `second-look`, read whether the desk commissions `hand-logs-count` over
`signer-promises`, and why: whether `front-page.md` writes the earlier long
view's main comparison in a sentence, sees `signer-promises` as that
comparison again, and gives the signer's merge a place as the day's event, in
the lead, under "Also today" or in brief. Read whether the long view's brief
asks for the earlier piece to be named in one sentence with its date, for what
has moved to be its news, and for the count to be read whichever way it cuts:
eleven releases that kept the rule, and three from one account that did not.
