# RiktigRefactor

*Riktig* (Swedish/Norwegian): correct, right, proper.

RiktigRefactor is a family of refactoring tools that **always preserve behavior**, including in weird edge cases, in untested code, and in very large and complicated code.
The bar: select an arbitrary chunk in the middle of a 10,000-line method, extract a new method, and ship to production without worry.

When a tool cannot prove a transformation is safe, it **refuses with a clear reason** instead of guessing.

## More AI and Less AI

RiktigRefactor is built with AI coding agents in mind.
Instead of asking an agent to refactor code, it can run these automated refactorings.
This should use a fraction of the tokens and produce results of consistently higher quality than direct agentic editing.
No "slop".

## Languages

Each language implements the [RiktigRefactor specification](https://github.com/RiktigRefactor/RiktigRefactor.Spec), which defines the principles, refactoring specs, protocol, and shared test format.

<!-- include: repos-table. path: /profile/repos-table.include.md -->
| Repo | What it is | Status |
|---|---|---|
| [RiktigRefactor.CPP](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | C++ implementation, built on clang LibTooling | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.CSharp](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | C# implementation, built on Roslyn | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.FuzzTesting](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting) | Tests the RiktigRefactor tools on real open-source projects | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | Java implementation, built on the JDK compiler API | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) | Python implementation | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | TypeScript implementation | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
| [RiktigRefactor.VSCode](https://github.com/RiktigRefactor/RiktigRefactor.VSCode) | VS Code extension, a thin client over each language server | ![Status: early development](https://img.shields.io/badge/status-early%20development-orange) |
<!-- endInclude -->

## Refactorings

| Refactoring | C++ | C# | Java | TypeScript | Python |
|---|:-:|:-:|:-:|:-:|:-:|
| Rename | ✅ | ✅ | ✅ | ✅ | ✅ |
| Extract IIFE | ✅ | ✅ | ✅ | ✅ | ✅ |
| Make method static | ✅ | ✅ | ✅ | ✅ | ❌ |
| Move static member | ✅ | ✅ | ✅ | ✅ | ❌ |
| Convert static method to instance method | ✅ | ✅ | ✅ | ❌ | ✅ |
| Extract object from arguments | ✅ | ❌ | ❌ | ❌ | ✅ |
| Replace duplicate method with call | ❌ | ✅ | ❌ | ❌ | ✅ |
| Move to module level | ❌ | ❌ | ❌ | ❌ | ✅ |
| Remove dead assignment | ❌ | ❌ | ❌ | ❌ | ✅ |
| Inline variable | ❌ | ❌ | ❌ | ❌ | ✅ |
| Return from each branch | ❌ | ❌ | ❌ | ❌ | ✅ |
| Replace parameter with value | ❌ | ❌ | ❌ | ❌ | ✅ |
| Unroll loop | ❌ | ❌ | ❌ | ❌ | ✅ |
| Extract constant | ❌ | ❌ | ❌ | ❌ | ✅ |
| Extract variable | ❌ | ❌ | ❌ | ❌ | ✅ |
| Inline function | ❌ | ❌ | ❌ | ❌ | ✅ |
| Remove unused import | ❌ | ❌ | ❌ | ❌ | ✅ |
| Introduce guard clause | ❌ | ❌ | ❌ | ❌ | ✅ |
| Extract generator | ❌ | ❌ | ❌ | ❌ | ✅ |
| Move to module | ❌ | ❌ | ❌ | ❌ | ✅ |

✅ available · ❌ not yet

### Future direction

- Refactorings that make untestable code easier to test
- Refactorings that make confusing code easier to read and understand
- Refactorings for carving independent modules out of shared code
- Refactorings for [Habit Hooks](https://github.com/habit-hooks/habit-hooks)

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

<details>
<summary>Build status</summary>

<!-- include: build-status. path: /profile/build-status.include.md -->
| Repo | Build and Test | Check links | Dependabot auto-merge | Fuzz | Prerelease | Publish | Release | Tidy Code |
|---|---|---|---|---|---|---|---|---|
| [RiktigRefactor.CPP](https://github.com/RiktigRefactor/RiktigRefactor.CPP) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/dependabot-auto-merge.yml) |  |  |  | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CPP/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.CSharp](https://github.com/RiktigRefactor/RiktigRefactor.CSharp) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/dependabot-auto-merge.yml) |  | [![Prerelease](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/prerelease.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/prerelease.yml) | [![Publish](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/_publish.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/_publish.yml) | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.CSharp/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.FuzzTesting](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/link-check.yml) |  | [![Fuzz](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/fuzz.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/fuzz.yml) |  |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.FuzzTesting/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.Java](https://github.com/RiktigRefactor/RiktigRefactor.Java) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/dependabot-auto-merge.yml) |  | [![Prerelease](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/prerelease.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/prerelease.yml) |  | [![Release](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/release.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/release.yml) | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Java/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) |  |  |  |  |  |  |  |  |
| [RiktigRefactor.Spec](https://github.com/RiktigRefactor/RiktigRefactor.Spec) |  | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.Spec/actions/workflows/dependabot-auto-merge.yml) |  |  |  |  |  |
| [RiktigRefactor.TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/dependabot-auto-merge.yml) |  |  |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript/actions/workflows/tidy-code.yml) |
| [RiktigRefactor.VSCode](https://github.com/RiktigRefactor/RiktigRefactor.VSCode) | [![Build and Test](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/build-and-test.yml) | [![Check links](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/link-check.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/link-check.yml) | [![Dependabot auto-merge](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/dependabot-auto-merge.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/dependabot-auto-merge.yml) |  |  |  |  | [![Tidy Code](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/tidy-code.yml/badge.svg)](https://github.com/RiktigRefactor/RiktigRefactor.VSCode/actions/workflows/tidy-code.yml) |
<!-- endInclude -->

</details>
