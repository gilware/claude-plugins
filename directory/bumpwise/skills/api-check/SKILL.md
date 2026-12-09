---
name: api-check
description: Check a Java or Kotlin library's change against the API of its last published release with Bumpwise, before committing or releasing. Use after changing public classes, methods, fields or Kotlin declarations of a published library (Maven or Gradle), when asked whether a change breaks users, which version comes next (major/minor/patch), or to prepare a release or changelog.
---

# Check the API against the last release

Bumpwise compares the library's compiled classes with the version published on Maven Central (or the repository the
project uses) and says whether the change breaks existing users, which semantic version is needed, and what the
compatible alternative is.

## Running Bumpwise

When the `bumpwise` MCP server's `check_api_compatibility` tool is available, use it. All its arguments are
optional: `project` for a module folder in a multi-module build, `exclude` for packages that aren't public API (for
example `com.acme.internal`), and `includeChangelog: true` when preparing a release.

Otherwise run it in the terminal from the library's folder. Use `bumpwise` when the command is installed
(`bumpwise version` answers), or run it through npm, pinned to a version:

```
npx -y @gilware/bumpwise@1.1.9 check
```

Both need Java 17 or later. The npm package downloads the Bumpwise command line from gilware.com once and checks its
SHA-256. Tell the user before the first run, since it downloads a file. If neither Java nor Node.js is installed,
point the user to https://gilware.com/bumpwise/cli/ and stop. In the terminal the options are `--project`,
`--exclude` and `--changelog`.

## When

- After editing the public API of a library that is published: public or protected classes, methods, fields,
  constructors, Kotlin parameters and defaults, sealed hierarchies.
- Before committing such a change, and before a release ("what is the next version?", "prepare the release",
  "write the changelog").
- Not for applications or code that isn't published as a library. If Bumpwise says there is no published release
  yet, say so and stop.

## How

1. Build the library the way the project is usually built (its README, `CLAUDE.md`, CI file or wrapper). Compiling
   is enough; tests aren't needed. Bumpwise reads compiled classes, so build again after each edit.
2. Check it: the tool, or `bumpwise check`.
3. Tell the user the verdict, the required bump and the next version in a few lines. In the terminal, the exit code
   is 0 when the change is compatible (or the declared version allows it), 1 for breaking changes the declared
   version doesn't allow, 2 when Bumpwise couldn't check.

## Acting on the result

- **Breaking changes found and not intended:** change the code to the compatible alternative Bumpwise gives (for
  example keep the old method, mark it `@Deprecated`, and delegate to the new one), build, and check again until it
  reports no breaking change.
- **Breaking on purpose:** say that the release needs a new major version, and list what users must change.
- **Declared version too low:** say which version the project should have. Change the version in the build file
  only when the user asks.
- **Packages reported that are internal:** suggest `exclude`, or an `exclude` list in `.bumpwise.yml` so the whole
  team gets the same result.

Never commit, tag or publish on your own because the check passed.
