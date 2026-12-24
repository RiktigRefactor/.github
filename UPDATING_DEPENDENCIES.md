# Updating dependencies

Dependabot updates the GitHub Actions and the .NET tools in `.config/dotnet-tools.json`.
No workflow runs on its pull requests, so check and merge them by hand.
These are updated by hand:

- .NET SDK, Node and gh: their versions in `.mise.toml`.
