# Maven/Gradle: widening a range with an inclusive upper bound excludes the new version

## Current behavior

`pom.xml` and `build.gradle` both use `junit:junit:[4.0,4.10]`.
The latest junit release is `4.13.2`.

Renovate proposes an update to `4.13.2`, but writes the range `[4.0,4.13]`:

| File | `currentValue` | `newVersion` | `newValue` |
| --- | --- | --- | --- |
| `pom.xml` | `[4.0,4.10]` | `4.13.2` | `[4.0,4.13]` |
| `build.gradle` | `[4.0,4.10]` | `4.13.2` | `[4.0,4.13]` |

`[4.0,4.13]` does not contain `4.13.2`, in Maven or in Gradle, so the build resolves `4.13` instead of the version named in the PR.

After that update is merged, Renovate finds no updates for junit at all (`currentVersion` is `4.13`, `updates` is empty), so later patch releases are never offered.

## Expected behavior

The new range contains the new version, for example `[4.0,4.13.2]`.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/49113
