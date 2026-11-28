(filter-versioning)=
# Filter Versioning
Regolith filters are versioned using [semantic versioning](https://semver.org/) assigned by their creators, commit SHAs in their Git repository, or npm package versions and dist-tags for filters from {ref}`npm registries<npm-filter-source>`. When you install a filter, Regolith saves the version of the filter in your {ref}`config file<project-config-file>` by default.

## Version Pinning

```{note}
If you're a filter developer looking for information about how to create versioned releases of your filter, see {ref}`Versioning Your Filter<versioning-your-filter>`.
```

When installing, you can optionally include a version key after two equals signs (`==`) (or after `@` for {ref}`npm filters<install-from-npm>`). The value provided decides whether the version of the installed filter will be pinned or not.

Version pinning makes sure that the filter is installed with the same version for everyone who runs the project, when they run `regolith install-all`.

For pinned versions of Git-hosted filters, you can use semver or the SHA of a commit in the Git repository:
- Specific version: `regolith install name_ninja==1.2.8`
- Commit SHA: `regolith install name_ninja==adf506df267d10189b6edcdfeec6c560247b823f`

If you prefer not to pin the version, you have two options:

- Unpinned Head: `regolith install name_ninja==HEAD` - This makes the install-all command always download the newest commit in the repository.
- Unpinned Latest: `regolith install name_ninja==latest` - This makes the install-all command always download the newest release of the filter.

If you don't specify a version, the `install` command will automatically choose a sensible default. It will first check for the latest release, and if no release is found (in the case of filters without releases), it will select the latest commit from the repository. In both cases, the installed version will be **pinned**.

In your `config.json`, each online {ref}`filter definition<filter-definitions>` will include a `version` field that specifies which version of the filter to use. For Git-hosted filters, this field can contain a semver version, commit SHA, or the strings `HEAD` or `latest`, corresponding to the version you specified when installing the filter. Filters from npm registries support additional version formats, described below.

(npm-filter-versions)=
## Versions of Filters From npm Registries
Filters from {ref}`npm registries<npm-filter-source>` accept exact versions and `latest` like other filters, plus anything else npm understands as a version: a [semver range](https://docs.npmjs.com/cli/using-npm/semver#ranges) like `^1.2.0` or `1.x`, or a [dist-tag](https://docs.npmjs.com/cli/commands/npm-dist-tag) like `next`. Regolith resolves ranges and dist-tags to the highest matching published version each time you run `regolith install-all`, so they aren't pinned. `HEAD` and commit SHAs don't apply to npm packages.
