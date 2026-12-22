# suvik

Duplicate dependency audit tool: suvik reads a JavaScript lockfile and shows which packages are installed more than once and who is responsible.

## Cost of copies

Three versions of one utility in a bundle cost bytes, and two copies of a library that keeps global state cost afternoons of debugging. The lockfile records everything needed to explain them, in a form nobody wants to read.

## Usage

```sh
suvik package-lock.json
suvik --why lodash
suvik --suggest --min-copies 3 pnpm-lock.yaml
```

npm, yarn and pnpm formats are recognised from their content. Nothing is installed or fetched.

## The report

Packages are ordered by the number of distinct versions, then by the disk space the extra copies occupy if `node_modules` is present. For each version the direct dependents are listed with the range they asked for. The range is the important part, since it tells you whether the duplication is forced.

## Forced or accidental

If one dependent wants `^3` and another `^4`, two copies are required until something upgrades. If all ranges overlap and two versions are still present, the lockfile simply has not been consolidated, and the package manager's dedupe command fixes it. suvik labels each group accordingly, which saves the effort of chasing the unfixable ones.

## Why chains

`--why` prints every path from your direct dependencies down to the package. Long chains are collapsed where they share a prefix. The first name in each chain is the one you control, and usually the one to upgrade.

## Suggestions

`--suggest` proposes upgrades of direct dependencies that would remove a duplicate, based only on ranges visible in the lockfile. Treat them as hypotheses until tested.

## Forcing versions

Resolution overrides can pin one release everywhere. Crossing majors that way is risky, and the affected consumers are listed.

## Budgets

Gate pipelines on a limit, or freeze today's situation and block growth. For mature codebases the baseline approach works best.

## Process result

Zero passes, one exceeds limits, two means parse failure.

## Split peers

Peer declarations imply a single shared instance. Split peers are ranked first, since registrations on one are unseen by its twin.

## Workspaces

With workspaces, local packages show up individually and the laggard is obvious. Filter to a single app to see only its own tree.

## About the byte figures

Installed byte totals are larger than what gets bundled. They are useful for priority, not for forecasting gains.

## Structured export

Structured output gives each repeated library its variants, requesters and classification for further processing. A version field guards downstream parsers against unannounced changes.
