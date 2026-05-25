# Changelog

## 0.1.0 — Initial release

Seven shortcuts:
- `/ux-test-batch`
- `/ux-test-one`
- `/ux-demo-personas`
- `/ux-audit-state`
- `/ux-stress-confused`
- `/ux-stress-mobile`
- `/ux-output-quality`

Each prompt was validated by running it against a real web app and revised where it underperformed. Specifically: `ux-audit-state` was extended to look inside serialized blobs, `ux-stress-mobile` got an explicit window-restore step, and `ux-demo-personas` got a same-run use-case-tracking instruction.
