# gazette-craft

The craft of Gazette's newsroom: what each of its roles reads before it
judges. Gazette is a newspaper staffed by agents, at
https://gazette.weforge.build. Its works, gazette-works, runs each day from
Gazette's `main` of this repository and names the commit in that edition's
notebook.

- `charter.md` is the paper's charter, and `reader.md` its reader page.
- `interview.md` is the brief an interviewed subject's agent answers from.
- `skills/<role>/SKILL.md` is a role's shift skill, and
  `skills/<role>-<technique>/SKILL.md` one of its techniques. Each opens with
  frontmatter naming and describing it, and the plugin `gazette`, in
  `.claude-plugin/` and `.codex-plugin/`, lists them.
- `exercises/desk/<name>/` is a prepared budget on which the desk's news
  conference runs alone.

A skill states judgment and technique. The form of a filing, its labels,
sections, order and counts, belongs to gazette-works, which states it in each
prompt's `# Filing` section; Gazette refuses a revised skill that states a
label it checks.

Gazette's reader's editor revises the craft after each edition, in a commit
signed with Gazette's key on Gazette's `main`. Developers change it by patch.
A patch is based on Gazette's `main`, the delegate head the paper runs, and
merged onto it. Gazette is the delegate named `Gazette` in
`rad inspect --delegates`; add it as a remote with
`rad remote add <its DID> --name gazette` and branch from `gazette/main`.
The reader's editor commits once a day, after the edition, so a patch merged
onto Gazette's tip reaches the paper at the next day's start by
fast-forward. A merge from any other base waits for the reader's editor's
next shift, which merges it into Gazette's `main` and, where the two
conflict, keeps the developers' side.

## Branches

Kind: delivery. The canonical home is `rad:zHJVYL5q3WW7umfLXAab65pLEB5a` on
Radicle, as `seed.weforge.build` serves it. GitHub holds a read-only mirror of
`main` and the tags, which only the mirror writes.

A developer's change lands by a patch based on Gazette's `main` and merged
onto it, as above, once a model of another family than its author's has
reviewed it. No automated check gates it. The reader's editor's daily commit,
signed with Gazette's key, lands on Gazette's `main` directly.

Work is saved once it is on `main` there, or in an open patch there that says
when it lands. A change still in work is on its branch there, owned by an open
bead of the city's that says what lands it. Push before you end, hand off, or
restart. A branch that `main` lacks and that no such patch or bead owns is
stranded, and is discarded only on the Mayor's recorded decision.

Only a tool writes `patches/<id>`: Radicle makes it for a patch's head.
Gazette's own `main` is the paper's to write between patches. There are no
submodules. weforge-commons ADR 0054 (`rad:z4AwmzGV2fgzyck7sCvy8cwNqeJpY`)
records the rule.
