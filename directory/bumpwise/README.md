# Bumpwise for Claude

Two skills that let Claude check Java and Kotlin code with Bumpwise:

- **dependency-upgrade:** before changing a dependency's version, what the new version breaks in your project: each
  place (file:line) that stops compiling or fails at run time. For Android libraries, also when the new version needs
  a higher minSdk, compileSdk or Android Gradle Plugin than your project has. Works for BOMs such as
  `androidx.compose:compose-bom` and for each version a Dependabot or Renovate branch changed.
- **api-check:** for a library you publish, whether your change breaks the API of its last release, which version
  comes next (major, minor or patch), and the compatible alternative.

Ask Claude something like "Can I upgrade Guava to 33.0?" or "Did my change break the API of the last release?", or
type `/bumpwise:dependency-upgrade` or `/bumpwise:api-check`. Bumpwise reads your compiled classes, so build the
project first.

## What you need

The Bumpwise MCP server. The skills use its tools; when they aren't available, Claude tells you and points you to the
Bumpwise website.

## What it connects to

Bumpwise runs on your computer. Your code and your project's files stay there. It connects to Maven repositories to
fetch the published versions of the libraries it compares: Maven Central and Google's Maven repository by default, or
the repositories you give it. It keeps those versions on your computer, so it fetches each one only once.

## License

The plugin files are under the MIT license. Bumpwise itself is free for any use under its own terms.

Bumpwise is also a plugin for IntelliJ IDEA and Android Studio.
