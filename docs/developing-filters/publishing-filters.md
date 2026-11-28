(publishing-filters)=
# Publishing Filters
Creating an {ref}`online filter<online-filters>` and uploading it to a public repository on any Git hosting service instantly makes it available for installation using the {ref}`regolith install<install-command>` command, provided users know the repository URL. You can also distribute GitHub-hosted filters as {ref}`GitHub releases<github-release-filters>`, or publish filters as packages to {ref}`npm registries<publishing-npm-filters>`.

## Adding Filters to the Default Resolver
To make your filter easily discoverable by Regolith users, you can add it to the {ref}`default filter resolver<default-filter-resolver>`.

The process is straightforward. All you need to do is create a pull request to the [resolver repository](https://github.com/Bedrock-OSS/regolith-filter-resolver) and add the URL to your filter's repository to the `repos.json` file.

The structure is very simple, it's a JSON file with a list of known repositories:
```json
{
    "known_repos": [
        // Add your repository URL here.
    ]
}
```
You can also contact the Regolith team on our [Discord server](https://discord.gg/UQ82Qrean7) and ask to add your repository for you.

The default resolver repository runs a GitHub Action every 24 hours to add new filters from the `known_repos` to the resolver. Note that one repository can have multiple filters, so if it's added to the list once, you can publish as many filters as you want without going through the process again.

(versioning-your-filter)=
## Versioning Your Filter
To release a version of your filter, create a git tag in your repository following the pattern `<filter-name>-<semver>`, where `<filter-name>` is the name of your filter and `<semver>` is a [semantic version](https://semver.org/) number. Then push the tag to your remote repository.

For example, to release version `1.0.0` of a filter called `my_filter`:

```bash
git tag my_filter-1.0.0
git push --tags
```

Once the tag is pushed, users can install that specific version with:

```
regolith install my_filter==1.0.0
```

A single repository can contain multiple filters, and each filter is versioned independently using its own prefixed tags. For more details on how users consume versioned filters, see {ref}`Filter Versioning<filter-versioning>`.

(github-release-filters)=
## Publishing Filters as GitHub Releases
Filters hosted on GitHub can also be published as ZIP files attached to a [GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases). This is useful when the filter needs files that are not stored in the repository, such as compiled executables, or when the repository is large and cloning it would be slow.

When a user with the {ref}`GitHub CLI<gh-cli-dependency>` (`gh`) installs a versioned filter from GitHub, Regolith first looks for a release with the same name as the tag of the version (`<filter-name>-<semver>`). It downloads the first file from this list that is attached to the release:

1. `<filter-name>-<semver>-<os>-<arch>.zip`
2. `<filter-name>-<semver>-<os>.zip`
3. `<filter-name>-<semver>.zip`

`<os>` and `<arch>` use the names from Go (the `GOOS` and `GOARCH` values), for example `windows-amd64`, `linux-amd64`, `linux-arm64`, `darwin-amd64` or `darwin-arm64`. This lets you publish a separate build of the filter for every platform and one generic file for the rest.

The ZIP file must contain the files of the filter directly in its root, with the `filter.json` file at the top level (not inside a folder):

```text
📦 <filter-name>-<semver>.zip
  📂 data
  📄 filter.json
  📄 <filter-script>
  📄 <other-filter-files>
```

To publish a filter as a GitHub release:

1. Create and push a version tag for your filter following the `<filter-name>-<semver>` format (see {ref}`Versioning Your Filter<versioning-your-filter>`).
2. Create a release on GitHub for that tag.
3. Upload one or more ZIP files matching the naming patterns above to your release (for example, `my_filter-1.0.0-windows-amd64.zip` for Windows and `my_filter-1.0.0.zip` as a generic fallback for other platforms).

Regolith falls back to installing the filter from the Git repository, as described in the previous section, when:
- the GitHub CLI is not available,
- there is no release for the version, or it has no matching ZIP file,
- the user installs a version that is not a `<filter-name>-<semver>` tag (for example `HEAD` or a commit SHA).

Because of that, the folder of the filter in the repository should still contain a working version of the filter, or at least a `filter.json` file.

Downloaded release files are stored in the {ref}`GitHub release cache<gh-release-cache>`.

(publishing-npm-filters)=
## Publishing Filters to npm Registries
Online filters can also be published as packages to the public npm registry or a private npm registry. Unlike a Git repository (which can contain multiple filters in separate subfolders), an npm package holds a single filter with its `filter.json` file at the root of the package:

```text
📂 <package-root>
  📂 data
  📂 test
  📄 filter.json
  📄 package.json
  📄 <filter-script>
  📄 <other-filter-files>
```

Make sure `filter.json` and all files your filter needs at runtime are included in the published package (for example, by listing them in the `files` field of `package.json`). Once published with `npm publish`, users can install the filter with `regolith install npm:<package-name>` (see {ref}`Installing From npm Registries<install-from-npm>`), using {ref}`npm<npm-dependency>` rather than Git.

See {ref}`npm Registries<npm-filter-source>` for how npm filters are represented in `config.json` and how users configure private registries with `.npmrc`.

## The regolith-filter Topic
To help users discover your filters on GitHub, add the `regolith-filter` topic to your repository. This makes your filter searchable using this URL: [https://github.com/topics/regolith-filter](https://github.com/topics/regolith-filter).

Previously, this topic was used to automatically add filters to the default resolver, but this is no longer the case.

```{note}
For more information on adding topics to your GitHub repository, refer to the official [GitHub documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics#adding-topics-to-your-repository).
```
