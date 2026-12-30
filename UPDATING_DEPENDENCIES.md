# Updating dependencies

Dependabot updates the GitHub Actions, the .NET tools in `.config/dotnet-tools.json` and the .NET SDK in `global.json`.
[A workflow](.github/workflows/dependabot-auto-merge.yml) merges its pull requests once every check has passed.
The check runs the README generators, without committing what they write.
These are updated by hand:

- Node and gh: their versions in `.mise.toml`.
