GPU.js was dormant for a long time. The last release before 2026 was **2.11.2
in January 2021**. This page summarises the work done since the project resumed
in July 2026 — what was fixed, what now guards it, and why the dependency
reduction in particular matters.

**Fifteen releases, 2.17.0 through 2.19.8**, 131 issues closed, and the open
issue list down to 63 deliberate keeps.

---

## Correctness

Fourteen library bugs have been fixed. They fall into a few clear groups.

### The library would not load at all

- **`new GPU()` threw in Chrome and Edge** (#844, #820). Those browsers define a
  native `window.GPU` for WebGPU, which blocked the bundle from claiming the
  global. The bundle now exports the class itself and claims the name over the
  WebGPU interface.
- **Strict-mode and ES-module loads threw** (#639). The global was installed as
  a getter with no setter, and the UMD wrapper assigns its export immediately
  afterwards — which throws in strict mode. It now has a write-swallowing
  setter.
- **The published bundle could be corrupted in transit** (#743, #744). acorn's
  unicode identifier tables were emitted as raw bytes, so serving `dist/`
  without a matching charset broke kernel parsing. All four artifacts are now
  verified ASCII-only on every build.

### Wrong numbers, silently

This is the most consequential group, because nothing throws — you just get the
wrong answer.

- **Float packing was inexact on Apple silicon** (#659). `encode32`/`decode32`
  leaned on `exp2`/`log2`/`pow`, which are approximate on some GPUs, and 1–2 ulp
  of error corrupts the packed bytes. Rewritten with exact constant-multiply
  arithmetic. The macOS suite went from **157 failures to 12**.
- **`divWithIntCheck` broke negative division** (#742).
- **`Int8Array` and `Int16Array` arguments read as garbage** (#701). `getBitRatio`
  reported 1 and 2 while signed arrays are transferred as `Float32Array`, so the
  texture was sized and decoded at the wrong width.
- **`/` silently truncated to an integer divide.** JavaScript has no integer
  division, but the transpiler emitted one, so `this.thread.x / 64` returned 0
  for every thread and graphical kernels rendered flat.
- **`>>` lost a bit on even operands.** `2 >> 1` returned 0, `8 >> 1` returned 3,
  because the divisor came from an approximate `pow()`. Odd operands had enough
  slack to survive, which made the breakage look arbitrary.
- **Bitwise `~` ignored the sign of its operand**, so `~(-1)` gave -2 and the
  common `~~x` truncation idiom never round-tripped.

### Would not compile

- **`i % 2 === 0` failed to compile** on hardware where integer division is
  already accurate — desktop Chrome, Firefox and Edge. `%` was typed as an
  integer but lowers to a float-returning GLSL helper, producing a comparison
  GLSL rejects.
- **Every kernel threw on WebGL1 without `OES_texture_float`.** `precision` was
  never defaulted on such a device, so the backend was unusable rather than
  degraded, with no fallback.

### Resources

- **Dynamic-output kernels leaked memory** (#841). Every `setOutput` leaked the
  replaced output texture into the kernel's cache, retained until destroy.
- **`GPU.destroy()` leaked the WebGL context entirely** for single-kernel
  instances, and left half the kernels alive otherwise — the destroy loop was
  mutating the array it was indexing. Browsers cap contexts at around 16 and
  then start evicting live ones.
- **`enableVertexAttribArray` was passed -1** whenever the GLSL compiler removed
  an unused attribute, raising `INVALID_VALUE` on every draw.

### Developer experience

- **Array-returning kernels were broken in `dev` mode** (#719).
- **`createKernel` is now typed as accepting a string source.** The runtime
  always accepted one, but TypeScript users could not use the form — and it is
  the *only* form that works on React Native, because Hermes discards function
  source.
- **`Math.random()` accepts a seed** (#850), making runs reproducible.

---

## What now guards it

GPU.js is a transpiler whose output is executed by a GPU driver, so its
behaviour depends on hardware. For most of the project's life the tests ran only
against `headless-gl`, a software renderer — which meant an entire class of bug
was structurally invisible.

**Continuous integration** was added first (#515): Linux, Node 22, xvfb. Because
the suite has platform-dependent failures on Mesa, it compares against a
recorded baseline and fails only on *new* failures, so the signal is meaningful
rather than perpetually red.

**Real hardware** followed. Every push now runs the browser bundle on **nine real
targets**:

| Real devices | Desktop browsers |
| --- | --- |
| iPhone 15 Pro (iOS 17) | Chrome / Windows 11 |
| iPhone 14 (iOS 16) | Firefox / Windows 11 |
| iPad Pro 12.9 (iOS 16) | Edge / Windows 11 |
| Samsung Galaxy S23 (Android 13) | Safari / macOS Sonoma |
| Google Pixel 7 (Android 13) | |

Physical phones and tablets, not emulators, because emulators do not reproduce
the mobile GPU drivers that actually break things. Two suites run on each:

- **Smoke** — around 60 checks per device covering kernel compilation and
  execution in `cpu`, `webgl` and `webgl2`.
- **Visual regression** — renders a flat fill, a gradient and a Mandelbrot and
  compares each GPU render against *the same device's CPU render*. Comparing
  pixels between devices does not work, because GPUs disagree by a least
  significant bit on ordinary rounding; the CPU renderer is identical
  everywhere, so it makes a reference that travels.

Both run locally against your working copy:

```bash
npm run make                 # the devices load dist/, so build first
npm run test:browserstack    # real iOS/Android
```

**Six of the fourteen bugs above were found this way, and none of them could
have been caught by any CI runner** — they only reproduce on particular
hardware. Two of those six were found by reading the device *console logs*,
which is worth knowing: browser consoles carry driver complaints that never
surface as a test failure.

The macOS suite now sits at **3 known failures**, down from 157 before this work.

Testing on real devices is provided free to open source projects by
[BrowserStack](https://www.browserstack.com/).

---

## Build modernization

The build was replaced in two deliberate steps, each independently verifiable.

**Step 1 — gulp to plain Node scripts.** The build accounted for 14 of 20
devDependencies, for a pipeline that ran in about two seconds, and only one of
its five tasks was really about bundling. `scripts/` now does the same work by
calling the libraries the gulp plugins wrapped, at the same versions. Output was
verified **byte-identical** for all five artifacts, three times: against a
reference build, after removing the packages, and after a clean install.

**Step 2 — browserify to [rolldown](https://rolldown.rs).** Smaller bundles,
with behaviour verified rather than assumed:

| bundle | before (gzip) | after (gzip) | |
| --- | --- | --- | --- |
| `gpu-browser.js` | 118,770 | 116,126 | −2.2% |
| `gpu-browser-core.js` | 77,352 | 75,740 | −2.1% |
| `gpu-browser.min.js` | 95,906 | 93,080 | −2.9% |
| `gpu-browser-core.min.js` | 63,277 | 60,213 | −4.8% |

Equivalence was checked directly: identical export surface, the #639 setter
intact, kernels producing the same values, both device suites green on all nine
targets, and the full QUnit suite in a browser returning identical counts from
both bundles.

`@gpujs/benchmark` made the same move, and **gpu.rocks** was migrated from
Create React App to Vite, which cut its build from about 60 seconds to under
three and its dependency tree from roughly 1,900 packages to 325.

---

# Supply chain risk

This deserves its own section, because in 2026 it is not a theoretical concern.

**Installed packages went from 717 to 302 — a 58% reduction.**

That number is the point. Every package in a dependency tree is code that runs
on a maintainer's machine and in CI, usually with a lifecycle script, usually
from an author nobody on the project has ever evaluated. The attacks that keep
hitting the JavaScript ecosystem — compromised maintainer accounts, malicious
post-install scripts, typosquats, protestware — operate through transitive
dependencies a project never chose directly and rarely audits. The most reliable
defence is not to have them.

Where it came from:

- **The gulp toolchain** — gulp, six `gulp-*` plugins, both `vinyl` packages,
  `merge-stream`, `browser-sync`: **267 packages** for tasks that are a few dozen
  lines of Node.
- **browserify** — a further **150 packages**, replaced by rolldown's 4.
- **`@gpujs/benchmark`** independently went from **114 transitive packages to 4**.

`@gpujs/benchmark` also shows how lopsided this can get. Its entire `lodash`
dependency existed for **two `cloneDeep` calls**, both on objects loaded from a
`.json` file — 64 and 24 bytes, containing nothing but nested objects and
strings. `structuredClone` is exactly equivalent for that, and lodash turned
out to be **94% of the published bundle**:

| bundle | with lodash (gzip) | with `structuredClone` (gzip) | |
| --- | --- | --- | --- |
| `benchmark.js` | 97,559 | 6,259 | −93.6% |
| `benchmark.min.js` | 28,750 | 3,565 | −87.6% |

4.9 MB on disk to deep-clone 88 bytes of JSON. Its runtime dependencies are now
`performance-now` and `readline-sync`. For comparison, replacing the *bundler*
in the same repository was worth −2.8% — the dependency audit was worth thirty
times more than the tooling upgrade.

One fix deserves calling out on its own: **`ordered-read-streams` was listed in
`dependencies`, not `devDependencies`.** It existed solely so `gulpfile.js` could
merge two build streams — purely a build concern — yet every consumer of GPU.js
installed it into production. It is gone. The runtime dependency list is now
four packages: `acorn`, `gl`, `gpu-mock.js`, `webgpu`.

Alongside that, **Dependabot alerts went from 51 to zero**, and one dependency
was vendored deliberately: `gl-wiretap`, whose unused filesystem-writing codegen
produced a critical-severity false positive against the minified bundle. The
vendored copy is byte-identical to upstream apart from those deleted lines, and
the header documents exactly what was removed and why.

## Why this matters now

Three things have changed about the environment GPU.js runs in:

1. **Attacks moved down the tree.** It is rarely the direct dependency that gets
   compromised; it is the one seven levels below that nobody has looked at since
   2019. A 58% smaller tree is a 58% smaller set of maintainer accounts that can
   be taken over on your behalf.
2. **Provenance is becoming table stakes.** Consumers increasingly need an answer
   to "what is in this and where did it come from". *Four runtime dependencies*
   is an answer. *Several hundred, plus a lockfile* is not.
   And note where the wins actually came from: swapping bundlers moved single
   digits, while asking *why is this dependency here at all* moved 94%. New
   tooling is the smaller half of the job.
3. **Abandonment is itself a security posture.** Unmaintained build tooling does
   not stay still — it accumulates advisories with no upstream fix, and the only
   remedies become pinning something vulnerable indefinitely or an emergency
   migration under pressure. Doing the migration deliberately, with
   byte-identical output as the gate, is the cheap version of a job that is
   otherwise expensive and urgent.

For a project that had been dormant for five years, this was the difference
between "still installs" and "still defensible".

---

# Reporting a problem

If you find a security issue in GPU.js, **please do not open a public issue.**

The project now has a security policy, and private vulnerability reporting is
enabled on `gpujs/gpu.js` and its sibling repositories:

- **[SECURITY.md](https://github.com/gpujs/gpu.js/blob/develop/SECURITY.md)** —
  scope, what is and is not a vulnerability, and how to report
- **[Report a vulnerability privately](https://github.com/gpujs/gpu.js/security/advisories/new)**

Worth reading before reporting, because it documents one boundary that catches
people out: **kernel source is code, not data.** `createKernel` accepts a raw
string and executes it, and `addNativeFunction` injects raw GLSL, so passing
untrusted source to GPU.js is equivalent to `eval` and is not a vulnerability in
the library. Kernel *arguments* are data, and anything that escapes them is very
much in scope.

Response window is 30 days. The policy also has a section on common automated
scanner findings, if a tool has flagged something in the bundle.

For anything not security-sensitive, the
[issue tracker](https://github.com/gpujs/gpu.js/issues) is the right place.
