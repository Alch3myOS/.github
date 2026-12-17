# Contributing to Alch3myOS

Thanks for helping. A few things keep the history clean and the builds working.

## Where things live

| What | Where |
|---|---|
| Manifest, OTA feed, most of the platform | [github.com/Alch3myOS](https://github.com/Alch3myOS) |
| Device, kernel and vendor trees | [github.com/Alch3myOS-Devices](https://github.com/orgs/Alch3myOS-Devices/repositories) |
| frameworks_base, ArcaniumUI, Settings and other large repos | [gitea.com/Alch3myOS](https://gitea.com/Alch3myOS) |
| vendor_extras | [gitlab.com/Alch3myOS](https://gitlab.com/Alch3myOS) |

Every repo uses the **`17`** branch: base your changes on it and open your pull request against it.

## Commits

- Subject as `component: short summary`, e.g. `SystemUI: fix the QS tile label color`.
- Explain the why in the body: what was wrong and how this fixes it.
- One change per commit; build and test it on a phone before you send it.
- **Cherry-picks keep their original author.** Use `git cherry-pick` (or `git am`) so the author
  and their copyright lines stay as they wrote them; add yourself only where you changed something.

## Bigger changes

New features, large refactors or anything that changes how the ROM looks: talk it through in the
[Telegram group](https://t.me/Alch3myDiscussion) first, so nobody's work goes to waste.
