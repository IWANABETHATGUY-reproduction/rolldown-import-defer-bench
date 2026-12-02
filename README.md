# Startup bench for `import defer` in Rolldown: a Hono app for workerd with four deferred routes

This bench measures how much `import defer` makes the startup of a bundle faster. It compares Rolldown with webpack 5.112.2. The app is a composite of open-source packages, not a real app.

- The core API (Hono, zod and drizzle-orm) is eager.
- The entry imports each of the four routes with `import defer * as`: the AI SDK (`/ai`), GraphQL Yoga (`/graphql`), React server rendering (`/ssr`) and `@aws-sdk/client-s3` (`/s3/*`).
- `app/main.template.js` is the source of the entry. `scripts/build.mjs` writes `app/main.eager.js` (plain imports) and `app/main.defer.js` (`import defer`) from it.

## Results: Rolldown v1.4.0

| Build                              | Startup, Node.js | Startup, workerd | First use of all 4 routes | Startup + all 4 routes | Size                |
| ---------------------------------- | ---------------- | ---------------- | ------------------------- | ---------------------- | ------------------- |
| Rolldown, no `import defer`        | 36.3 ms          | 60.1 ms          | 0 ms                      | 35.9 ms                | 1,390,425 B         |
| Rolldown + `import defer`          | 21.8 ms (−40%)   | 22.8 ms (−62%)   | 25.8 ms                   | 47.7 ms (+33%)         | 1,474,391 B (+6.0%) |
| webpack 5.112.2, no `import defer` | 36.7 ms          | 59.9 ms          | 0 ms                      | 36.2 ms                | 1,414,291 B         |
| webpack 5.112.2 + `import defer`   | 19.1 ms          | 20.8 ms          | 21.5 ms                   | 40.8 ms                | 1,426,390 B         |

| Route      | Rolldown, first use | webpack, first use |
| ---------- | ------------------- | ------------------ |
| `/ai`      | 8.4 ms              | 9.0 ms             |
| `/graphql` | 8.8 ms              | 6.3 ms             |
| `/s3/*`    | 7.5 ms              | 3.0 ms             |
| `/ssr`     | 0.9 ms              | 3.4 ms             |

- Rolldown: commit `9f9ec52472` of rolldown/rolldown. The v1.4.0 release commit `ba05c34587` changes only version numbers after it.
- Each build is one minified file (`codeSplitting: false`, `platform: 'neutral'`). webpack uses terser.
- Node.js 26.8.1 (V8 14.6): `vm.SourceTextModule` compiles and evaluates the file (`scripts/timing-runner.mjs`). Each sample uses a new process. Each build gets 2 warm-up samples, then 30 samples. The values are medians.
- "First use" is the time to read the `default` export of the deferred namespace of a route, after startup. This read evaluates the route and its deferred closure.
- workerd: the value is the time from `new Miniflare()` to `await mf.ready`, minus the time of an empty Worker (`scripts/workerd-ready.mjs`). The values are medians of 30 samples.
- The run was on 2026-12-02, on an Apple M3 Pro. The build gave no warning, and the `eager` and `defer` bundles give the same responses in Node.js and in workerd (`scripts/smoke.mjs`, `scripts/workerd-smoke.mjs`).

### Reads after evaluation

`repro/steady-state` reads a member of a deferred namespace in a loop, after the module is evaluated. One read took 3.5 ns with Rolldown v1.4.0, 9.7 ns with webpack and 9.7 ns with Rspack 2.3.1 (median of 3 runs, each the best of 7 loops, `results/steady-state-v1.4.0.txt`).

## Earlier run: the feature branch (2026-11-10)

The first version of this README measured rolldown `1b6a25326`, a commit of the feature branch [`feat/import-defer-pife`](https://github.com/rolldown/rolldown/tree/feat/import-defer-pife). That branch has tree-shaking changes that v1.4.0 does not have. The run on 2026-12-02 measured the bundles of the earlier run again, in the same rounds as the v1.4.0 bundles. They gave almost the same values as before, so the differences below come from the code, not from the machine.

| Value                                    | `1b6a25326`, 2026-11-10 | `1b6a25326`, again on 2026-12-02 | v1.4.0          |
| ---------------------------------------- | ----------------------- | -------------------------------- | --------------- |
| Startup, Node.js                         | 19.5 ms (−46%)          | 19.9 ms                          | 21.8 ms (−40%)  |
| Startup, workerd                         | 20.1 ms (−66%)          | 21.1 ms                          | 22.8 ms (−62%)  |
| First use of all 4 routes                | 18.3 ms                 | 18.8 ms                          | 25.8 ms         |
| Size against no `import defer`           | +0.26%                  | +0.26%                           | +6.0%           |
| Modules in the bundle (no defer: 640)    | 684                     | 684                              | 1,093           |
| One read after evaluation                | 1.4 ns                  | 1.5 ns                           | 3.5 ns          |

Most of the 453 extra modules in the v1.4.0 `defer` bundle are re-export files: 122 from `@aws-sdk/client-s3`, 75 from `@graphql-tools/utils`, 72 from `zod` and 57 from `@smithy/core`. The `/graphql` and `/s3/*` routes, which use these packages, have the largest first-use increase. [rolldown#11980](https://github.com/rolldown/rolldown/issues/11980) tracks the tree-shaking work.

On the branch, the init wrapper of a deferred module is a PIFE (a function expression in parentheses, which V8 compiles eagerly) on all platforms. v1.4.0 does the same. In the earlier run, this change made the first use of all 4 routes 28.8 → 20.6 ms and the startup 22.1 → 21.0 ms (rolldown `3fe730b4a`, `defer` and `defer-pife`).

## Builds

The sha1 column has the first 12 characters of the SHA-1 of each bundle, as in `results/builds-*.json`. A build at each rolldown commit below gives a bundle with the same sha1.

| Build                                  | Source                    | Variant         | sha1           |
| -------------------------------------- | ------------------------- | --------------- | -------------- |
| Rolldown v1.4.0, no `import defer`     | rolldown `9f9ec52472`     | `eager`         | `cda9973be9c6` |
| Rolldown v1.4.0 + `import defer`       | rolldown `9f9ec52472`     | `defer`         | `f47370c49b95` |
| Branch, no `import defer`              | rolldown `1b6a25326`      | `eager`         | `d13b28831ef0` |
| Branch + `import defer`                | rolldown `1b6a25326`      | `defer`         | `d668397ab24e` |
| Branch, `import defer`, no PIFE        | rolldown `3fe730b4a`      | `defer`         | `6a0482bbe7c5` |
| Branch, `import defer`, with PIFE      | rolldown `3fe730b4a`      | `defer-pife`    | `87de2c2c5a6b` |
| webpack, no `import defer`             | `tools/`, webpack 5.112.2 | `webpack-eager` | `7b2d75bb15f0` |
| webpack + `import defer`               | `tools/`, webpack 5.112.2 | `webpack-defer` | `699a9a2a34bc` |

## Raw data

`results/` has the raw data:

- v1.4.0 run: `timing-node-v140-table.json`, `timing-workerd-ready-v140-table.json`, `builds-dist-v140.json` and `steady-state-v1.4.0.txt`.
- Earlier run: `timing-node-final-table-fixed.json`, `timing-workerd-ready-final-table-fixed.json`, `builds-dist-{fixed,p1,3fe730b4a}.json` and `steady-state.txt`.
- `builds-others.json`: the webpack and Rspack bundles.

Each key names the folder of a bundle:

- `dist-v140:eager` and `dist-v140:defer`: Rolldown v1.4.0.
- `dist-p1:eager`: branch, no `import defer`.
- `dist-fixed:defer`: branch + `import defer`.
- `dist-3fe730b4a:defer`: branch, `import defer`, no PIFE.
- `dist-p1:defer`: branch, `import defer`, with PIFE. It is the same bundle as `defer-pife` of `3fe730b4a`.
- `webpack-eager` and `webpack-defer`: webpack.
- The other keys of the earlier run are builds of intermediate states of the branch. These states are not commits.

## Run the bench

1. Install the packages of the app, and webpack and Rspack in `tools/`:

   ```sh
   npm ci
   npm ci --prefix tools
   ```

2. Build rolldown at the commit. First set up the tools as in [Setup the project](https://rolldown.rs/development-guide/setup-the-project). A debug build is enough, because the build profile does not change the output.

   ```sh
   git clone https://github.com/rolldown/rolldown.git ../rolldown
   git -C ../rolldown checkout 9f9ec52472   # 1b6a25326 for the earlier run
   (cd ../rolldown && just build-rolldown)
   export ROLLDOWN_DIST=../rolldown/packages/rolldown/dist
   ```

3. Build the bundles, and check that all bundles give the same responses:

   ```sh
   node scripts/build.mjs                 # dist/<variant>/worker.mjs, results/builds.json
   node scripts/build-others.mjs webpack  # dist/webpack-<variant>/worker.mjs, results/builds-others.json
   node scripts/smoke.mjs eager defer webpack-eager webpack-defer
   ```

   `build-others.mjs` adds its builds to `results/builds-others.json`, and it prints all rows of that file. Thus it also prints the Rspack rows of the run above.

4. Measure the startup and the first use in Node.js:

   ```sh
   C=eager/startup,eager/all,defer/startup,defer/all
   C=$C,webpack-eager/startup,webpack-eager/all,webpack-defer/startup,webpack-defer/all
   for r in ai graphql s3 ssr; do C=$C,defer/$r,webpack-defer/$r; done
   node scripts/time.mjs --rounds 30 --warmup 2 --configs "$C" --out results/timing-node.json
   ```

   For `<variant>/startup`, `totalMs` is the startup. For `<variant>/<route>` and `<variant>/all`, `touchMs` is the first use, and `allMs` is the startup plus the first use.

5. Measure the startup in workerd. Subtract the median of the `empty` config from each value.

   ```sh
   node scripts/workerd-ready.mjs 30 eager,defer,webpack-eager,webpack-defer results/timing-workerd.json
   ```

6. For the reads after evaluation:

   ```sh
   node repro/steady-state/build.mjs
   for t in rolldown webpack rspack; do echo "$t $(node repro/steady-state/run.mjs repro/steady-state/out/$t.mjs)"; done
   ```

   `runStatic` is the read through the deferred namespace, and `runEager` is the same read through an eager namespace.

The timings change with the load of the machine. Close other programs, and compare medians, not means.
