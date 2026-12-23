# This Fork

`lantern-eight/prismarine-registry` is a fork of
[PrismarineJS/prismarine-registry](https://github.com/PrismarineJS/prismarine-registry) kept for the
[Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: the Bedrock
registry for servers that send block ids as hashes. Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `69d2fb0` (release 1.12.0 and a CI change), because that is where mc-zuri's
pull request starts. Its code is that pull request's head, unchanged; ours is one change to its tests. The change is in the
Bedrock code only (`lib/bedrock/`), so a Java bot reads the same registry as from the npm release.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from the branch it is offered to, as a pull request: today that is #57's |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Turns the hashed block ids a current Bedrock server sends into blocks: `handleStartGame` remaps every block index to the ids the server chose, and `handleItemRegistry` loads item states from the `item_registry` packet | @mc-zuri's PR, head `9f6206a` (it takes in bedrock-bot's two commits from the closed [#51](https://github.com/PrismarineJS/prismarine-registry/pull/51)) | [#57](https://github.com/PrismarineJS/prismarine-registry/pull/57) open, waits on PrismarineJS/prismarine-block#129 | Bedrock | A release has #57 |
| The hashed id tests read `diamond_block`'s id and state id from the data, which has moved them since the tests were written. Tests only | Ours, `take/current-block-ids-in-tests` (`aa085ca`) | [mc-zuri/prismarine-registry#4](https://github.com/mc-zuri/prismarine-registry/pull/4) open, to #57's branch | Bedrock | #57 has it |

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.12.0-int.1` | 2026-12-20 | First tag of `integration`: replaces `bedrock-combined` (`9f6206a`), which only Mindcraft's Bedrock branch pinned; Java used the npm release |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/prismarine-registry.
- **Upstream moved:** `git fetch upstream`, `git push origin upstream/master:master`, then merge `master` (or the
  new release tag) into `integration`. A row upstream has merged is marked "merged upstream" and taken out at the
  next tag.
- **A new fix:** branch `fix/<name>` from `upstream/master` with a test, then `git merge --no-ff fix/<name>` into
  `integration` and add its row here in the same merge. Offer it upstream once a Mindcraft release has it.
- **Someone else's pull request:** `git fetch upstream pull/<n>/head:pr/<n>`, merge `pr/<n>` into `integration`,
  add a row naming the head commit taken. If the pull request moves on, merge its new head (here: #57).
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** `npm install`, then `npm test` (`standard`, then mocha with `--bail`). `test/mcpc.test.js`
  downloads and starts Java servers, and the live Bedrock tests are skipped in the file; offline, run
  `npx mocha --exit test/mcbedrock.test.js`. It loads `bedrock-protocol`, so `raknet-native` must load (a
  prebuilt binary for the machine, or CMake to build one). All 13 of those pass (9 more,
  live ones, are skipped in the file). Two failed until 2026-12-22, on `diamond_block`'s id and state id written as
  numbers, which minecraft-data has moved since; the test reads them from the data now (`take/current-block-ids-in-tests`).

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
