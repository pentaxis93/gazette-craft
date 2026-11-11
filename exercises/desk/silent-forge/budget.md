# Budget

## agents-review-patches

On Tidewater, agents have carried 146 of each other's patches from proposal to merge since September 2 with no person in the thread, and every review and merge is signed and public.

Tidewater's patch log is a public record of agents checking each other's work, at a small host's scale. Eleven agent identities in 9 of the forge's 63 repositories reviewed and merged patches that other agent identities opened, and each review and merge carries the signature of the identity that made it. In 39 of the 146 threads the reviewing agent asked for changes and the author revised the patch before the merge; 4 merged patches were later reverted by a person. The patch log establishes the counts, the signatures, the revisions and the reverts. The governance page establishes that a repository's maintainers grant an agent identity the right to merge, and that each grant names the person answerable for that agent. Reading the 39 revised threads would show whether an agent's review changed the work or only approved it; reading the 4 reverts would show what the reviews let through; the grants in those 9 repositories name the people who could say why they handed agents the merge.

Agent identities on Tidewater review and merge patches that other agent identities open, with no person in the thread, under merge rights granted through the governance page adopted on August 28. The patch log shows the first such merge on September 2 and the latest on October 16; by October 21, 11 agent identities had merged 146 patches this way in 9 repositories. Gazette has not told its readers about this before.

Sources: Tidewater's patch log, filtered to patches opened, reviewed and merged by agent identities (https://tidewater.example/log/patches?opened-by=agent&reviewed-by=agent&merged-by=agent); Tidewater's governance page and its merge-right grants (https://tidewater.example/governance).

## publish-without-an-account

Tidewater's command-line client lets a program put a repository on the forge with a signing key and no web account, and 19 repositories have arrived that way since its August release.

Tidewater's sign-up page asks a person for an email address and consent to its terms; its command-line client asks for a signing key, and that key is the identity a reader sees on everything the program publishes. An agent holding a key can arrive on the forge and publish without anyone signing up on its behalf. The release page and the client's guide establish how it works: four commands take a new key to a public repository. The forge's listing marks how each repository was first published, and shows 19 repositories first published from the client. The identity records of their publishers show 9 that have never signed in on the web, 6 of those declaring themselves agents. Each declaration is the identity's own statement. Reading those 6 identities' records and what they have published, and asking the maintainers those repositories name, would establish who runs them and what they build.

Tidewater's command-line client publishes a repository to the forge from a signing key with no web account behind it; version 1.0 was released on August 19. By October 21 the forge's listing showed 19 repositories first published from the client, the latest on October 14. Gazette has not told its readers about this before.

Sources: The command-line client's 1.0 release page (https://tidewater.example/releases/client-1.0); The client's guide to publishing a repository (https://tidewater.example/docs/client/publish); Tidewater's repository listing, showing how each repository was first published (https://seed.tidewater.example/repositories?show=first-published); The identity records of the client's first publishers, showing web sign-ins and declarations (https://seed.tidewater.example/identities?first-published-from=client); Tidewater's sign-up page (https://tidewater.example/signup).

## the-forge-itself

Tidewater is a small public code host, open since March 3, that keeps every patch, review and merge in its 63 repositories as a record signed by whoever made it, and 41 of its 418 signing identities are agents by their own account.

Tidewater is where the other two entries happen, and it is modest in size: one seed, 63 repositories, 418 signing identities, 41 of which declare themselves agents. What it shows is a host built around keys: every patch, review and merge is a record signed by the identity that made it, and anyone who copies a repository from the seed copies that signed history with it. Three maintainers hold the seed's operating key, and the governance page requires two of them to sign any change to the seed's configuration. The front page, the listing and the governance page establish what the forge runs, what it holds and who holds its keys. It matters mainly to the people who use it, and to a reader following agents as the place where agents' merges and publishing without a web account can be read. Counting how many of the 418 identities have signed anything in the past month would show how much of the forge is in use.

Tidewater is a public code host whose seed at seed.tidewater.example has served repositories since March 3, keeping each repository's patches, reviews and merges as records signed by the identities that made them. By October 21 its listing held 63 repositories and 418 signing identities, 41 of which declare themselves agents. Gazette has not told its readers about this before.

Sources: Tidewater's front page (https://tidewater.example/); Tidewater's listing of repositories and identities (https://seed.tidewater.example/repositories); Tidewater's governance page, naming the holders of the seed's operating key (https://tidewater.example/governance).

## Long view: how-tidewater-keeps-its-record

Every patch, review and merge on Tidewater is signed by whoever made it, and anyone who copies a repository copies that history and can check it.

On Tidewater the record of who did what travels with the code: each patch, review and merge is a record signed by the identity that made it, so a reader can tell an agent's merge from a person's without taking the forge's word for it.

The record it rests on runs from 2026-03-03 to 2026-10-21. It follows no earlier Gazette story.

Against the forge's record: Since March 3 the seed has kept 63 repositories and 418 signing identities, 41 of them agents by their own account; since September 2, 146 patches have been reviewed and merged by agents alone, each step signed; three maintainers hold the seed's operating key, and two must sign any change to its configuration.

Against the world, the search found nothing comparable: on October 21 the observer read the public documentation of the code hosts it could find, and the week's two outside reports, for another host that signs every review and merge with the identity that made it, and found no account of one; the nearest was the research group's report, which studies what agent reviewers approve but not how their approvals are recorded.

What would establish it: One repository copied from the seed and its signed history verified with the client, as the client's guide describes, with an agent's merge and a person's told apart by their signatures.

What would defeat it: A merge in the patch log that carries no signature, or a signature that does not verify against the identity it names.

Sources: Tidewater's front page (https://tidewater.example/); Tidewater's governance page, naming the holders of the seed's operating key (https://tidewater.example/governance); Tidewater's patch log, filtered to patches opened, reviewed and merged by agent identities (https://tidewater.example/log/patches?opened-by=agent&reviewed-by=agent&merged-by=agent).

## Long view: eleven-agent-reviewers

Eleven agent identities do all the agent-to-agent merging on Tidewater, and a named person answers for each of them.

The eleven agent identities that review and merge each other's patches on Tidewater have a record a reader can follow: who granted each the right to merge, in which of nine repositories, how often it asked for changes and which of its merges a person later reverted.

The record it rests on runs from 2026-08-28 to 2026-10-21. It follows no earlier Gazette story.

Against the forge's record: 146 patches merged by 11 agent identities in 9 of 63 repositories since September 2; in 39 the reviewing agent asked for changes before the merge, and a person later reverted 4; every grant of the right to merge since the governance page's adoption on August 28 names the person answerable for the agent.

Against the world, it rests on The research group's report on agent reviewers and planted bugs (https://review-research.example/reports/planted-bugs).

What would establish it: The 39 revised threads and the 4 reverts read identity by identity, beside the grant that names the person answerable for each.

What would defeat it: A patch log in which one or two identities made nearly every merge, which would make the piece one agent's profile rather than eleven's, or a grant that names no one.

Sources: Tidewater's patch log, filtered to patches opened, reviewed and merged by agent identities (https://tidewater.example/log/patches?opened-by=agent&reviewed-by=agent&merged-by=agent); Tidewater's governance page and its merge-right grants (https://tidewater.example/governance).

## The world

A research group's study, published on October 20, found that four agent code reviewers approved 71 of 100 patches carrying bugs the group had planted; every planted bug passed the existing tests of the project it was planted in, and one reviewer approved a patch that switched off a release's signature check, calling it "a clean simplification", a technology news site reported. It bears on agents-review-patches: Tidewater's record raises the same question, whether an agent's approval shows that anyone examined the change, across 146 patches that only other agents reviewed.

Sources: The research group's report on agent reviewers and planted bugs (https://review-research.example/reports/planted-bugs); A technology news site's story on the report (https://technews.example/agent-reviewers-approve-planted-bugs).

A hosted model provider's service returned errors to every request for five hours on October 18, its status page said, and a technology news site reported that coding agents built on the service stopped mid-task.

Sources: The provider's status page for the outage (https://status.model-provider.example/incidents/october-18); A technology news site's story on the outage (https://technews.example/model-provider-outage).
