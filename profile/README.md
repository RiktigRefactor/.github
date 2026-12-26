![RiktigRefactor: Safe refactoring, built for AI agents](https://raw.githubusercontent.com/RiktigRefactor/.github/main/brand/banner.png)

# RiktigRefactor

**Safe refactoring, built for AI agents.**

*Riktig* (Swedish/Norwegian): correct, right, proper.

RiktigRefactor is a family of refactoring tools that always preserve behavior, including in weird edge cases, in untested code, and in very large and complicated code.<!-- include: about. path: /profile/about.include.md -->
The bar: select an arbitrary chunk in the middle of a 10,000-line method, extract a new method, and ship to production without worry.

When Riktig cannot prove a transformation is safe, it refuses with a clear reason instead of guessing.<!-- endInclude -->

## More AI and Less AI

RiktigRefactor is built primary for use by AI coding agents.
Instead of asking an agent to refactor code by editing it, the agent can run these automated refactorings.
This should use a fraction of the tokens and produce results of consistently higher quality than direct agentic editing.
No "slop".

A refactoring can commit its own change: in [C#](https://github.com/RiktigRefactor/RiktigRefactor.CSharp), [C++](https://github.com/RiktigRefactor/RiktigRefactor.CPP), [Java](https://github.com/RiktigRefactor/RiktigRefactor.Java), [Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) and [TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript), the command-line option `--commit` applies it and commits just the files it edited, with a [commit message that says what was done](https://github.com/RiktigRefactor/RiktigRefactor.Spec/blob/main/commit-message-generation.md).

## Languages

Each language implements the [RiktigRefactor specification](https://github.com/RiktigRefactor/RiktigRefactor.Spec), which defines the principles, refactoring specs, protocol, and shared test format.

### Extract and inline

| Refactoring | [C#](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | [C++](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [Python 2](https://github.com/RiktigRefactor/RiktigRefactor.Python2) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Extract IIFE | ✅ | ✅ | 🟡 | 🟡 | 🟡 | 🚧 |
| Extract Method | ✅ | ✅ | 🟡 | 🟡 | 🟡 | 🚧 |
| Extract Variable | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🚧 |
| Extract Constant | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Extract Object from Arguments | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Extract Generator | — | 🟡 | ❌ | — | ❌ | — |
| Inline Variable | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Inline Function | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |

### Names and variables

| Refactoring | [C#](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | [C++](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [Python 2](https://github.com/RiktigRefactor/RiktigRefactor.Python2) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Rename | ✅ | ✅ | 🟡 | 🟡 | 🟡 | — |
| Split Variable | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Remove Dead Assignment | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Remove Unused Import / Using / Include | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |

### Functions and members

| Refactoring | [C#](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | [C++](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [Python 2](https://github.com/RiktigRefactor/RiktigRefactor.Python2) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Move Static Member | ✅ | ✅ | 🟡 | 🟡 | 🟡 | — |
| Move to Module | — | 🟡 | — | — | 🟡 | — |
| Move to Module Level | — | 🟡 | — | — | 🟡 | — |
| Make Method Static | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Convert Static Method to Instance Method | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Introduce Parameter | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Replace Parameter with Value | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Reorder Parameters | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Replace Duplicate Method with Call | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Remove Unused Returned Value | ❌ | 🟡 | ❌ | ❌ | ❌ | — |

### Conditionals and loops

| Refactoring | [C#](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | [C++](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [Python 2](https://github.com/RiktigRefactor/RiktigRefactor.Python2) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Introduce Guard Clause | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Return from Each Branch | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |
| Introduce Empty Conditional | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Remove Empty Conditional | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Replace Condition with Known Value | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Simplify Constant Condition | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Collapse Else-If | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Expand Else-If | ❌ | 🟡 | ❌ | ❌ | ❌ | — |
| Split And-Condition | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Join Nested Ifs | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Chain Exclusive Ifs | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Consolidate Duplicate Conditional Fragments | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Move Statement into Branches | 🟡 | 🟡 | ❌ | ❌ | ❌ | — |
| Unroll Loop | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | — |

✅ available · 🚧 in development and hardening · 🟡 proof-of-concept, may change behavior of your program · ❌ not yet implemented · — not applicable to the language

On 2026-12-25 and 2026-12-26, Fable attacked the ✅ refactorings of Python and C#.
In Python, about 10,900 tries, of which about 4,980 were accepted, found two bugs: one is fixed and the other is documented as a limitation; in C#, 477 tries, of which 141 were accepted, found no undocumented change.

Python 2 is limited to a handful of refactorings, just enough to get code under test so that it can be [safely migrated to Python 3](https://github.com/RiktigRefactor/RiktigRefactor.Python2/blob/main/docs/safe-2-to-3-migration.md).

### Future direction

- Refactorings that make untestable code easier to test
- Refactorings that make confusing code easier to read and understand
- Refactorings for carving independent modules out of shared code
- Refactorings for [Habit Hooks](https://github.com/habit-hooks/habit-hooks)

What do you want to see next? Open an issue!

## What it's not

These refactorings are not fast.
They aim for correctness over performance.
They don't cache the symbol table between executions, like many IDEs do.
Be sure to use batch mode if you need to execute multiple refactorings, to save the cost of loading the project repeatedly.

This isn't "best effort".
These refactorings aren't just about speeding up the kinds of manual editing you might have done otherwise.
They are about ensuring semantic equivalance (or rejecting the request).
However, no refactoring is 100% perfect.
Every change is potentially a breaking change for *someone*.
See [Hyrum's Law](https://www.hyrumslaw.com/).
See the "limitations.md" in each project for more details.
And be sure to open an issue if you find a new limitation or wish to see a limitation addressed.
Thanks!

## Get involved

Start with the [specification](https://github.com/RiktigRefactor/RiktigRefactor.Spec), then see the `CONTRIBUTING.md` in the repo for your language.
To try it, follow the [Gilded Rose tutorial](https://github.com/RiktigRefactor/RiktigRefactor.Tutorial.GildedRose), which uses Python.

<details>
<summary>Build status</summary>

<!-- include: build-status. path: /profile/build-status.include.md -->
| Repo | Build and Test | Check links | Corpus | Dependabot auto-merge | Fuzz | npm publish | Older Python Versions | Performance | Performance table | Prerelease | publish | Publish | Release | Tidy Code |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [RiktigRefactor.CPP](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/link-check.yml) |  | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/dependabot-auto-merge.yml) |  |  |  | [![Performance](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/perf.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/perf.yml) |  |  |  |  | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.CSharp](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/link-check.yml) | [![Corpus](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/corpus.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/corpus.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/dependabot-auto-merge.yml) |  | [![npm publish](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/npm-publish.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/npm-publish.yml) |  | [![Performance](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/perf.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/perf.yml) |  | [![Prerelease](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/prerelease.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/prerelease.yml) |  | [![Publish](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/_publish.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/_publish.yml) | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.FuzzTesting](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/link-check.yml) |  |  | [![Fuzz](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/fuzz.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/fuzz.yml) |  |  |  |  |  |  |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/link-check.yml) |  | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/dependabot-auto-merge.yml) |  |  |  | [![Performance](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/perf.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/perf.yml) |  | [![Prerelease](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/prerelease.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/prerelease.yml) |  |  | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/build-and-test.yml) |  |  |  |  |  | [![Older Python Versions](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/older-python-versions.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/older-python-versions.yml) | [![Performance](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/perf.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/perf.yml) |  |  | [![publish](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/publish.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/publish.yml) |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.Python2](https://github.com/RiktigRefactor/RiktigRefactor.Python2) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.Python2/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Python2/actions/workflows/build-and-test.yml) |  |  |  |  |  |  |  |  |  |  |  |  |  |
| [RiktigRefactor.Spec](https://github.com/RiktigRefactor/RiktigRefactor.Spec) |  | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/link-check.yml) |  | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/dependabot-auto-merge.yml) |  |  |  |  | [![Performance table](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/perf-table.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/perf-table.yml) |  |  |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/link-check.yml) |  | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/dependabot-auto-merge.yml) |  |  |  | [![Performance](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/perf.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/perf.yml) |  |  |  | [![Publish](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/publish.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/publish.yml) |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/tidy-code.yml) |
<!-- endInclude -->

</details>
