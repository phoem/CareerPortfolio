# man-page-profile-no-history

This is a variant of [man-page-profile](../man-page-profile/README.md) without the History section and its career timeline. Two things fill that space:

- **Leadership section** (after Currently): an intro covering 15+ years leading ISPrime engineering, up to 10 people at a time, followed by four points. These are taking projects from an unclear problem to production, training the company, mentoring two beginners into leaders, and setting direction on Advantive's Architecture Team.
- **Second deep-dive** (in Featured, below PrimeHTTPD): VirtualDir, with an inline SVG of the syscall hooks, prefix rule table, `virtualdir_control` syscall, and `vdcli`. It also has four design-decision notes. The diagram's example paths are labeled illustrative.

Because VirtualDir now has a deep-dive, its Selected work card was replaced with a KeepClean and StatCache card, and those two were removed from the "Also" line.

The page runs Name, Synopsis, Description, Scale, Featured (PrimeHTTPD, VirtualDir), Selected work, Currently, Leadership, Tools, and See also. The layout, lenses, scale tiles, and light/dark toggle match `man-page-profile`. The lenses use the same `data-key` values, so the KeepClean and StatCache card takes the `kernel` position that the VirtualDir card holds in the original.

Use it when a shorter page fits better, such as when the full work history is already on the attached resume, or when the timeline's employment gaps and short roles would distract from the target role.

## Editing rules

Follow the editing rules and publishing steps in [man-page-profile](../man-page-profile/README.md). When a fix is made to shared parts of `man-page-profile/template.html`, such as facts, styles, the toggle, or the lenses, make the same change here so the two templates don't drift apart.
