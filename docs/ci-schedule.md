# Scheduled runs

The organization's repositories share one pool of free GitHub-hosted runners, about 20 jobs at a time. Scheduled workflows that start at the same minute queue behind each other and behind the pull requests of that hour, so each repository has its own slot. Times are UTC; a repository's scheduled workflows use exactly these cron lines.

GitHub starts a scheduled run hours after its line: 5 to 11 of them in December 2026, a nightly of 00:37 at 07:36. The nightly lines stand that much earlier, so that the runs fall into 21:00 to 05:00, when nobody waits for a pull request. Look at the real starts now and then (`gh run list --event schedule`), and move the lines when the delay changes.

| Repository | Nightly `ci` | Weekly `codeql` | Weekly `scorecard` |
|---|---|---|---|
| maul-unicode | `7 16 * * *` | `11 8 * * 1` | `17 9 * * 0` |
| maul-window | `22 16 * * *` | `41 8 * * 1` | `22 9 * * 0` |
| maul-rhi | `37 16 * * *` | `11 8 * * 2` | `27 9 * * 0` |
| maul-locale | `52 16 * * *` | `41 8 * * 2` | `32 9 * * 0` |
| maul-vfx | `7 17 * * *` | `11 8 * * 3` | `37 9 * * 0` |
| maul-ui | `22 17 * * *` | `41 8 * * 3` | `42 9 * * 0` |
| maul2d | `37 17 * * *` | `11 8 * * 4` | `47 9 * * 0` |
| maul3d | `52 17 * * *` | `41 8 * * 4` | `52 9 * * 0` |
| maul-audio | `7 18 * * *` | `11 8 * * 5` | `57 9 * * 0` |
| maul-nav | `22 18 * * *` | `41 8 * * 5` | `2 10 * * 0` |
| maul-anim | `37 18 * * *` | `11 8 * * 6` | `7 10 * * 0` |
| maul-tween | `52 18 * * *` | `41 8 * * 6` | `12 10 * * 0` |
| kest | `7 15 * * *` | `11 8 * * 0` | `17 10 * * 0` |
| rawframe-engine | `37 15 * * *` | `53 15 * * *`, nightly | `22 10 * * 0` |

A repository's other scheduled workflows (screen readers, differentials, extended device suites) run inside its nightly slot as jobs of `ci`, or start 8 minutes after it, where no other slot begins: `extended` of `rawframe-engine` at `45 15 * * *`, `nightly` of `maul-anim` at `45 18 * * *`. In `.github`, `maul-family` runs at `13 7 * * *`, after every nightly, `ci-image` at `23 3 * * 1`, and `outside-news`, a job of seconds, every 15 minutes.
