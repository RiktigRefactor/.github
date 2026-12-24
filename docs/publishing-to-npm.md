# Publishing a RiktigRefactor tool to npm

Goal, in every language:

```shell
npm install -g riktig-XX
riktig-XX skill
```

## Design

- The package name is the command name; platform packages go under `@riktigrefactor`.
- `bin` is the tool itself (if the tool is written in Node) or else a dependency-free JavaScript launcher that finds the runtime and runs the tool (if the tool is needs a different runtime).
- An environment variable (`RIKTIG_PYTHON`, `RIKTIG_DOTNET`, `RIKTIG_JAVA`) overrides how the launcher finds the runtime.
- With no runtime new enough, the launcher exits with 2 and says what it needs.
- The launcher answers `skill` from the bundled `SKILL.md`, without the runtime.

| Package       | Runtime                                                                              | Published |
| ------------- | ------------------------------------------------------------------------------------ | :-------: |
| `riktig-ts`   | Node; no launcher required.                                                          |    ✅     |
| `riktig-py`   | The user's Python 3.13 or later: virtual environment, `py -3`, `python3`, `python`.  |    ✅     |
| `riktig-cs`   | The user's .NET SDK (`MSBuildWorkspace` needs it); ship the framework-dependent dll. |    ✅     |
| `riktig-java` | A bundled `jlink`ed Java 25, one platform package each.                              |           |
| `riktig-cpp`  | None; native binaries, one platform package each, as `optionalDependencies`.         |           |

## Steps

1. Check the name is free: `npm view riktig-XX` answers 404.
1. Add a `skill` command and `SKILL.md`, if the tool lacks them.
1. Add `package.json`: `bin`, `files` limited to what runs, version matching the language's own.
1. Test the launcher; add `node` to `.mise.toml` if the tests need it.
1. README: an npm badge, and an **Install** section before **What it can do**.
1. Add a publish job: push to main only builds the package and uploads it as a workflow artifact; a manual run publishes, without a version `X.Y.Z-main.N` as `next`, and with one that version as `latest`. Use npm trusted publishing, gated by a repository variable, from a top-level workflow: npm matches the workflow that was triggered, not a reusable one it calls.
1. Run `./build-and-test`, then install the packed tarball into a scratch project and try it.
1. Commit: `^ F Add a skill command…`, then `. e Publish to npm as riktig-XX`.
1. Publish the first version by hand: `npm publish`, after `npm login` once per machine. The npm account needs 2FA turned on, or it fails with `E403`; approve each publish in the browser. npm shows `0.0.0-stage` for several minutes first.
1. On npmjs.com, add the workflow as the trusted publisher. Set the repository variable: `gh variable set NAME --body true --repo RiktigRefactor/REPO`.
1. Bump the version past the published one (in every file that holds it), push, run the publish workflow by hand, and check `npm view riktig-XX dist-tags`.
1. Mark the language ✅ in the table above.

See [RiktigRefactor.TypeScript](https://github.com/RiktigRefactor/RiktigRefactor.TypeScript) and [RiktigRefactor.Python](https://github.com/RiktigRefactor/RiktigRefactor.Python) for working examples.
