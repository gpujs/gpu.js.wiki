A number that surprises people: **GPU.js is 71% tests.** The test tree is two
and a half times the size of the library it tests.

Measured on `develop` shortly after 2.19.9, counting git-tracked lines and
excluding `dist/` (build output):

| area | lines | share |
| --- | --- | --- |
| `test/` | 43,312 | **70.9%** |
| `src/` (the library) | 16,994 | 27.8% |
| `src/vendor/` (gl-wiretap) | 462 | 0.8% |
| `scripts/` (the whole build system) | 296 | 0.5% |
| **total** | **61,064** | |

Inside the test tree:

| suite | lines | files | what it is |
| --- | --- | --- | --- |
| `test/features` | 20,726 | 165 | every language construct, per backend and precision |
| `test/internal` | 16,336 | 79 | the compiler's own machinery: function nodes, type inference, textures |
| `test/issues` | 3,936 | 58 | one regression test per bug that ever shipped |
| `test/browserstack` | 1,185 | 2 | the real-device runner: smoke, visual regression, full-suite |
| `test/playwright` | 178 | 2 | the full suite in real Chromium, from Node |

## Why a 2.5:1 ratio is the right shape here

For most libraries this ratio would be extravagant. GPU.js is a **compiler**,
and compilers are all edge cases: every test is really a tiny program plus its
expected output, and the meaningful unit of coverage is *language construct ×
backend × precision × mode*, which multiplies fast. That product is where the
3,700-test browser suite comes from.

There is also a dimension source coverage cannot capture at all: the library's
observable behaviour depends on **which GPU driver executes its output**.
The same `src/` lines produce right answers on one machine and wrong ones on
another — an eight-year bug lived in exactly that gap, wrong on every Windows
browser and invisible everywhere else. The only tests that could catch it are
whole programs run on real drivers, and those are test-tree lines, not source
lines.

## What each part buys

**`test/issues` is a regression museum** — 58 exhibits, one per shipped bug,
each demonstrably failing on the tree it was written against. It is the part
of the tree that would hurt most to lose: the features suite describes what
the compiler should do, but the issues suite remembers every way it has
actually been wrong.

**The runners are astonishingly cheap for what they do.** The entire
Playwright harness — which runs all ~3,700 browser tests in about two and a
half minutes and survives crashing tests — is 178 lines. The complete
BrowserStack runner, covering physical phones, tablets and four desktop
browsers, is 1,185. Between them, 1,363 lines of runner stand guard over
16,994 lines of compiler; they found roughly half of the bugs fixed in the
2026 revival.

**The build system is smaller than any single test file that matters.** After
the gulp and browserify migrations, `scripts/` is 296 lines total. A build
should be boring; this one finally is.

## The standard the tests are held to

Line counts say nothing about whether tests can actually fail, so the suite is
held to a discriminating-test discipline, documented in `CLAUDE.md` and
practiced in review: **every new regression test is run against the unfixed
tree first, and must fail there** — a test that passes both ways is worse
than none, because it certifies nothing while looking like coverage.

The hoisting work around #300 is a worked example. Its tests were audited by
mutation: disable the linearizer and eight cases fail; disable loop-header
normalization and six fail; disable only the `continue` rewrite and *exactly
the two continue-semantics cases* fail. That last mutation also exposed a
test whose data happened to pass either way — it was replaced with one that
can tell the difference.

Numbers drift as the tree grows; treat the ratios, not the digits, as the
point.
