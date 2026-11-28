[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/prima1999/desk-spec-jq-20261127-entry/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/prima1999/desk-spec-jq-20261127-entry/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

# The jq in JavaScript desk: a round's entry

This is the whole entry for a round of the spec-jq build on make.fun: one file, `DESK.json`, naming the campaign the
entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the
design the campaign's desk credits while the round is open, each one a submission the desk checked on the
house's hidden cases against jq 1.8.2's own outputs.

Bounty: https://make.fun/bounty/desk-spec-jq-20261127

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Run it

Join the round with the desk CLI from the kit directory:

    node cli/makefun.mjs desk join --campaign spec-jq --keypair ~/.makefun/keypairs/https_make.fun.json

The campaign builds a clone of jq, the command-line JSON processor, in plain JavaScript (ES modules, Node.js, no
dependencies), whose public entry point is `jq(filter, input)` in `src/index.js`. The house wrote its design and
published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which splits the work into leaves,
each with its weight, its parent leaves and the files it owns. Leaves are sent to the desk one at a time:

    node cli/makefun.mjs desk submit <file>... --unit <open unit> --made-from <head>

and followed with `node cli/makefun.mjs desk status <submission> --wait`.
