# Bumpwise for Claude

Two skills that let Claude check Java and Kotlin code with [Bumpwise](https://gilware.com/bumpwise/cli/):

- **dependency-upgrade:** before changing a dependency's version, what the new version breaks in your project: each
  place (file:line) that stops compiling or fails at run time. For Android libraries, also when the new version needs
  a higher minSdk, compileSdk or Android Gradle Plugin than your project has. Works for BOMs such as
  `androidx.compose:compose-bom` and for every version a Dependabot or Renovate branch changed.
- **api-check:** for a library you publish, whether your change breaks the API of its last release, which version
  comes next (major, minor or patch), and the compatible alternative.

Ask Claude something like "Can I upgrade Guava to 33.0?" or "Did my change break the API of the last release?", or
type `/bumpwise:dependency-upgrade` or `/bumpwise:api-check`. Bumpwise reads your compiled classes, so build the
project first.

## What you need

Java 17 or later. Claude runs Bumpwise in the terminal: the `bumpwise` command if you installed it
(https://gilware.com/bumpwise/cli/), otherwise `npx -y @gilware/bumpwise@1.1.8`, which also needs Node.js.

## What it connects to

Bumpwise runs on your computer. Your code and your project's files stay there. It connects to:

- npm and gilware.com, when Claude runs it through `npx`: npm for the small launcher package, gilware.com for the
  Bumpwise command line, downloaded once per version and checked against its SHA-256. The site counts downloads per
  file, day and kind of client. It stores no IP address and no identifier.
- Maven repositories, to download the published versions of the libraries it compares: Maven Central and Google's
  Maven repository by default, or the repositories you give it. Downloaded versions are cached on your computer.

## License

The plugin files are under the MIT license. The Bumpwise command line is free for any use under its own terms:
https://gilware.com/legal/cli-license/.

Bumpwise is also a plugin for IntelliJ IDEA and Android Studio: https://gilware.com/bumpwise/ide/
