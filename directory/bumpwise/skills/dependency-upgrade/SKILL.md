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

Use the `check_dependency_upgrade` tool of the Bumpwise plugin in the Gilware marketplace: pass `dependency` (`GROUP:ARTIFACT`), `to` (the new
version; leave it out for the latest release) and, in a multi-module build, `project` for the module.

If the tool isn't available, tell the user that this skill uses the tools of the Bumpwise plugin in the Gilware
marketplace, then stop.

## How

1. Build the project the way it is usually built, before changing the version. Bumpwise reads the compiled classes,
   and the version the project uses now from its build files.
2. Check the upgrade with the tool.
3. Tell the user the verdict and the places it lists. Each place names the method, field or class that changed and,
   for a moved class, where it went.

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
- **Several dependencies changed** (a Dependabot or Renovate update): check each changed dependency with the tool.

Bumpwise doesn't see uses through reflection or code that isn't compiled, and it checks the dependency itself, not
the other dependencies its new version brings in.
