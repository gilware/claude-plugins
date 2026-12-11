---
name: dependency-upgrade
description: Check what a dependency upgrade breaks in a Java or Kotlin project (Maven or Gradle, Android included) with Bumpwise, before changing the version, including a BOM such as compose-bom or spring-boot-dependencies. Use when asked to upgrade, bump or update a dependency, to review a Dependabot or Renovate pull request, or when a build fails after a version change with NoSuchMethodError, NoClassDefFoundError, a missing method or a checkAarMetadata error.
---

# Check a dependency upgrade

Bumpwise compares the version of a dependency the project uses now with the new one, and finds each breaking change
in the project's compiled classes: the places (file:line) that will stop compiling or fail at run time. For Android
libraries it also says when the new version needs a higher minSdk, compileSdk or Android Gradle Plugin than the
project has.

## Running Bumpwise

When the `bumpwise` MCP server's `check_dependency_upgrade` tool is available, use it: pass `dependency`
(`GROUP:ARTIFACT`), `to` (the new version; leave it out for the latest release) and, in a multi-module build,
`project` for the module.

Otherwise run it in the terminal from the project's folder. Use `bumpwise` when the command is installed
(`bumpwise version` answers), or run it through npm, pinned to a version:

```
npx -y @gilware/bumpwise@1.2.0 upgrade GROUP:ARTIFACT:VERSION
```

Both need Java 17 or later. The npm package downloads the Bumpwise command line from gilware.com once and checks its
SHA-256. Tell the user before the first run, since it downloads a file. If neither Java nor Node.js is installed,
point the user to https://gilware.com/bumpwise/cli/ and stop.

## How

1. Build the project the way it is usually built, before changing the version. Bumpwise reads the compiled classes,
   and the version the project uses now from `pom.xml`, `build.gradle(.kts)` or `gradle/libs.versions.toml`.
2. Check the upgrade: the tool, or `bumpwise upgrade GROUP:ARTIFACT:VERSION` (leave out `:VERSION` for the latest
   release; add `--project` with the module's folder in a multi-module build, and `--from` when Bumpwise can't read
   the current version).
3. Tell the user the verdict and the places it lists. Each place names the method, field or class that changed and,
   for a moved class, where it went. In the terminal, the exit code is 0 when the upgrade is safe for this project,
   1 when it breaks something, 2 when Bumpwise can't tell.

## Acting on the result

- **Safe:** change the version.
- **Breaks places:** change the version and fix each listed place (a moved class: the new name; a removed method:
  look in the new version's API or release notes for the replacement). Build again and run the tests.
- **Marked source only:** compiled code still runs, but recompiling fails. Fix it the same way.
- **Needs a higher minSdk, compileSdk or Android Gradle Plugin** (Android libraries): the build fails even if no
  code changed. Tell the user. Raising minSdk drops older devices, and raising compileSdk or the plugin can mean
  other changes, so it's their decision. Otherwise stay on the current version.
- **A BOM** (`androidx.compose:compose-bom`, `com.google.firebase:firebase-bom`,
  `org.springframework.boot:spring-boot-dependencies`): pass the BOM itself. The answer starts with a line about the
  BOM, then gives one result per library it moves. A library marked "cannot tell" needs a check of its own.
- **Several dependencies changed** (a Dependabot or Renovate update): `bumpwise upgrade --changed-since origin/main`
  in the terminal checks every version the branch changed.

Bumpwise doesn't see uses through reflection or code that isn't compiled, and it checks the dependency itself, not
the other dependencies its new version brings in.
