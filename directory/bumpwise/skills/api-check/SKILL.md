---
name: api-check
description: Check a Java or Kotlin library's change against the API of its last published release with Bumpwise, before committing or releasing. Use after changing public classes, methods, fields or Kotlin declarations of a published library (Maven or Gradle), when asked whether a change breaks users, which version comes next (major/minor/patch), or to prepare a release or changelog.
---

# Check the API against the last release

Bumpwise compares the library's compiled classes with the version published on Maven Central (or the repository the
project uses) and says whether the change breaks existing users, which semantic version is needed, and what the
compatible alternative is.

## Running Bumpwise

Use the `check_api_compatibility` tool of the Bumpwise plugin in the Gilware marketplace. All its arguments are optional: `project` for a module
folder in a multi-module build, `exclude` for packages that aren't public API (for example `com.acme.internal`), and
`includeChangelog: true` when preparing a release.

If the tool isn't available, tell the user that this skill uses the tools of the Bumpwise plugin in the Gilware
marketplace, then stop.

## When

- After editing the public API of a library that is published: public or protected classes, methods, fields,
  constructors, Kotlin parameters and defaults, sealed hierarchies.
- Before committing such a change, and before a release ("what is the next version?", "prepare the release",
  "write the changelog").
- Not for applications or code that isn't published as a library. If Bumpwise says there is no published release
  yet, say so and stop.

## How

1. Build the library the way the project is usually built (its README, CI file or wrapper). Compiling
   is enough; tests aren't needed. Bumpwise reads compiled classes, so build again after each edit.
2. Check it with the tool.
3. Tell the user the verdict, the required bump and the next version in a few lines.

## Acting on the result

- **Breaking changes found and not intended:** change the code to the compatible alternative Bumpwise gives (for
  example keep the old method, mark it `@Deprecated`, and delegate to the new one), build, and check again until it
  reports no breaking change.
- **Breaking on purpose:** say that the release needs a new major version, and list what users must change.
- **Declared version too low:** say which version the project should have. Change the version in the build file
  only when the user asks.
- **Packages reported that are internal:** suggest `exclude`, or a shared `exclude` list in the project's Bumpwise
  configuration so the whole team gets the same result.

Never commit, tag or publish on your own because the check passed.
