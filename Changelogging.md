# Changelogging

As described at the top of `CHANGELOG.md`, we based our format in the specification [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Changelog Matrix

You can use this table to determine if a change needs a changelog or not

| Type of change | Changelog Entry (heading) |
| - | - |
| New feature | ✅ **Added** |
| Modification to existing features | ✅ **Changed** |
| Bug fixes | ✅ **Fixed** |
| Breaking changes | ✅ **Changed** (in top of the list using `**(!)**` at start) | 
| Changes in Docs | ⛔ |
| Low-level changes that don't affect user in any way | ⛔ |

## Changelogging PR

When creating the PR changelog, in order to prevent merge conflicts, we use **changelog files**:

- We create a file using the PR number in `./changelog/`, i.e if my PR is [#1117](https://github.com/kaplayjs/kaplay/pull/1117), the file would be `./changelog/1117.md`.

In this file we track the changes like we would do in `CHANGELOG.md`

```md
### Fixed

- Fixed `finish()` being able to complete an already finished tween, and prevented `timeLeft` 
from going negative and `currentTime` from exceeding the 
duration (#1117) - @imaginarny
```

