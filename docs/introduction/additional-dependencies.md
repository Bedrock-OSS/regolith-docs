(additional-dependencies)=
# Additional Dependencies

Regolith can function as a stand-alone tool for generating Minecraft packs with your local filters. However, to fully leverage the power of Regolith and access filters shared online, additional dependencies may be required. These dependencies depend on your workflow. This section provides recommendations and requirements for using Regolith filters from the internet.

(git-dependency)=
## Git
Git is the most widely used version control system in the world and is the most common, highly recommended dependency for Regolith. Most online filters—as well as {ref}`filter resolvers<filter-resolvers>`—are hosted in Git repositories (such as GitHub), and Regolith relies on Git to download them for your projects.

While Git is strongly recommended for the vast majority of workflows, it is not strictly required for every online filter: some filters can be installed from {ref}`npm registries<npm-filter-source>` using npm, and versioned filters on GitHub can be downloaded from {ref}`GitHub releases<github-release-filters>` if you use the GitHub CLI.

You can download Git from its official website:
[https://git-scm.com/download/](https://git-scm.com/download/)

(gh-cli-dependency)=
## GitHub CLI
The [GitHub CLI](https://cli.github.com/) (`gh`) is an optional dependency that allows Regolith to download versioned filters hosted on GitHub from ZIP files attached to their {ref}`GitHub releases<github-release-filters>`.

When `gh` is installed and logged in (for example, via `gh auth login`), Regolith checks for a matching release archive before cloning the repository with Git. This can make installing filters from large repositories faster and enables installing filters that distribute precompiled builds through GitHub releases. If the GitHub CLI is not installed or not logged in, Regolith falls back to downloading filters with Git.

You can download the GitHub CLI from its official website:
[https://cli.github.com/](https://cli.github.com/)

(npm-dependency)=
## npm
[npm](https://www.npmjs.com/) (version 7.18 or newer, bundled with [NodeJS](https://nodejs.org/en/download/)) is an optional dependency used by Regolith to install online filters published to {ref}`npm registries<npm-filter-source>`, as well as to install package dependencies for {ref}`NodeJS filters<node-filters>`.

If `npm` is not on your system PATH, you can configure its location using the {ref}`npm_runner<npm-runner>` property in your user configuration.

## Filter Runners

Regolith supports filters written in various programming languages. To use these filters, you need to install the appropriate runtime environment. Installation instructions for each runtime can be found on the pages dedicated to specific filter types:
- {ref}`Python<python-filters>`
- {ref}`NodeJS<node-filters>`
- {ref}`Deno<deno-filters>`
- {ref}`Java<java-filters>`
- {ref}`Nim<nim-filters>`
- {ref}`.NET<dotnet-filters>`

These runtimes are optional unless you intend to use filters written in the corresponding languages. Some filter types do not require a runtime

- {ref}`Shell Filters<shell-filters>` run shell commands directly.
- {ref}`Executable Filters<executable-filters>` use precompiled executables.
