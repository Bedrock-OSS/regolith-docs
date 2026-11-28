(online-filters)=
# Online Filters

Online filters are hosted online, most commonly in Git repositories (typically on GitHub, optionally distributed via {ref}`GitHub releases<github-release-filters>`) or as packages published to {ref}`npm registries<npm-filter-source>`. This is perfect for a filter that you want to make public, or potentially share internally in a team.

You can install online filters using the {ref}`regolith install<installing-filters>` command.

If you want to learn by example, you can check out the {ref}`Create Online Filter Tutorial<create-online-filter-tutorial>`. It gives you a quick step-by-step guide but doesn't go into the details of the filter development that you can find here.

(online-filter-sources)=
## Filter Sources
The {ref}`filter definition<filter-definitions>` of an online filter in `config.json` says where Regolith downloads the filter from. You usually don't write it by hand, because the {ref}`regolith install<installing-filters>` command adds it for you.

Online filters can be distributed through Git repositories (directly from the repository or via GitHub releases) or through npm registries. All online filter types share the same core components (`filter.json`, `data` folder, and `test` folder), described in {ref}`Shared Filter Components<shared-online-filter-components>`.

(git-filter-source)=
## Git Repository Filters
Hosting filters in a Git repository is the most common way to distribute online filters. One repository can hold many filters.

### Configuration in `config.json`
The `url` property points to a Git repository. Write it without the `https://` prefix:
```json
"filterDefinitions": {
    "name_ninja": {
        "url": "github.com/Bedrock-OSS/regolith-filters",
        "version": "1.2.4"
    }
}
```

The name of the filter definition (`name_ninja`) matches the name of the folder that holds the filter at the root of the repository.

The `version` property can be a semantic version, a commit SHA, `HEAD`, or `latest`. A semantic version like `1.2.4` refers to the `<filter-name>-<version>` tag of the repository (`name_ninja-1.2.4` here). See {ref}`Filter Versioning<filter-versioning>` for what each value does and {ref}`Versioning Your Filter<versioning-your-filter>` for how to release versions.

Downloading filters directly from Git repositories requires {ref}`Git<git-dependency>`.

(online-filter-structure)=
### Repository Structure
Each filter in a Git repository must have its own folder at the root of the repository. The folder name becomes the filter's name:
```text
📂 <root>
  📂 <filter-name>
    📂 data
    📂 test
    📄 filter.json
    📄 <filter-script>
    📄 <other-filter-files>
  📄 <other-project-files>
```

- `<root>`: Root of the repository. Filters must be in direct subfolders of the root.
- `<filter-name>`: Main folder of the filter. Its name determines the filter name.
- `data`: The {ref}`data folder<online-filters-data-folder>` of the filter (explained below).
- `test`: The `test` folder of the filter (explained below).
- `filter.json`: Mandatory {ref}`filter configuration file<filter-json>` (explained below).
- `<filter-script>`: Script or executable for the filter. It must be referenced correctly in the `filter.json` file.
- `<other-filter-files>` and `<other-project-files>`: You can have any other files you need anywhere in your project.

## GitHub Release Filters
Filters hosted on GitHub can also be distributed as ZIP archives attached to {ref}`GitHub releases<github-release-filters>`. They use the same `url` and `version` definition in `config.json` as regular Git repository filters.

When a user with the {ref}`GitHub CLI<gh-cli-dependency>` (`gh`) installs a versioned filter from GitHub, Regolith looks for a matching ZIP archive attached to the release and downloads it instead of cloning the repository. This is useful for distributing compiled executables or files not committed to Git, as well as speeding up downloads from large repositories. Without the GitHub CLI or a matching release archive, Regolith falls back to installing the filter directly from the Git repository.

Unlike a Git repository where each filter lives in a `<filter-name>` subfolder, a GitHub release ZIP archive places the filter's files (`filter.json`, `data`, scripts, etc.) directly at the root of the archive. Otherwise, its files follow the same conventions as a {ref}`Git repository filter<online-filter-structure>`. See {ref}`Publishing Filters as GitHub Releases<github-release-filters>` for naming patterns, archive layout, and publishing steps.

(npm-filter-source)=
## npm Registry Filters
Online filters can also be published as packages to an npm registry.

### Configuration in `config.json`
The `npm` property names a package published to an npm registry, including its scope if it has one:
```json
"filterDefinitions": {
    "my-regolith-filter": {
        "npm": "@my-scope/my-regolith-filter",
        "version": "1.0.0"
    }
}
```

The `version` property is required. Besides an exact version and `latest`, it accepts any version that npm understands, like the `^1.0.0` range or a `next` dist-tag. See {ref}`Filter Versioning<npm-filter-versions>`.

Regolith downloads the package with {ref}`npm<npm-dependency>`, version 7.18 or newer. If npm isn't on your PATH, set its location with the {ref}`npm_runner<npm-runner>` property of the user configuration. npm runs in the root of the project, so it uses the same registries and credentials as `npm install` would there, from your `.npmrc` files. For example, to download the `@my-scope` packages from a private registry:
```ini
@my-scope:registry=https://npm.example.com/
//npm.example.com/:_authToken=${NPM_TOKEN}
```

### Package Structure
Unlike a Git repository, an npm package holds a single filter. Its files follow the same layout as a `<filter-name>` folder in a {ref}`Git repository filter<online-filter-structure>` (`filter.json`, `data`, scripts, etc.), placed directly at the root of the package alongside `package.json`.

See {ref}`Publishing Filters to npm Registries<publishing-npm-filters>` for how to package and publish a filter to npm.

(shared-online-filter-components)=
## Shared Filter Components
All online filter types share the same `filter.json` configuration, `data` folder, and `test` folder conventions.

(filter-json)=
### filter.json
The `filter.json` file is a critical component of online filters. It defines the filter's properties and behavior.

Example:
```json
{
  "description": "A Hello World Filter - this will be displayed as a description on website pages.",
  "exportData": true,
  "filters": [
    {
      "runWith": "python",
      "script": "./hello_world.py"
    }
  ]
}
```

#### description: string
The description property is optional and is the only one that doesn't affect the behavior of the filter. It's a convention for writing a machine-readable description of the filters that can be used by web scrapers that search for the filters on GitHub. You can read more about making your filter discoverable in the {ref}`Publishing Filters<publishing-filters>` section.

(filter-property-export-data)=
#### exportData: bool
The exportData property changes how Regolith handles the {ref}`data folder<data-folder>` of the filter when you {ref}`run Regolith<running-filters>`. It allows the destructive modification of the data folder of the filter. This applies to any changes, including those made by other filters.

Under the hood, when Regolith finishes running on the copy of the project files, it exports the data folders of the filters that use the `exportData` property back to the source files. This happens only after successful runs, so it's safer than it would be if the changes were made directly to the source files.

This feature was added to let the filters remember their state between runs. Most of the filters don't need this feature. Moving the files back and forth would be a waste of processing time and the `exportData` property is disabled by default.

```{warning}
Currently the ability to export data is unique to the online filters. The local filters can't use this feature, which makes the development of the filters that modify their data folder more difficult.
```

#### filters: list
Defines the {ref}`filter definitions of your online filter<online-filter-definition>`.

(online-filters-data-folder)=
### Data Folder
The `data` folder stores default configuration files for the filter. When a user runs `regolith install`, the contents of this folder are copied to their project's `data` folder under a namespace matching the filter name. This happens only if the user doesn't already have a data folder with the same name as the filter. This way, Regolith prevents overwriting the user's data specific to their project.

You can learn more about this flow {ref}`here<data-folder>`.

### Test Folder
The `test` folder is intended for {ref}`creating tests<testing-filters>` for the filter. It is treated differently during the {ref}`installation process<installing-filters>` than any other folder. The content of the test folder is not copied to the {ref}`project cache<project-cache>` so if you're developing a filter, don't make it rely on the content of the test folder, when it runs the files won't be there.
