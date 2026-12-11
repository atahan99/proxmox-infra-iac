# 7: No off-site backup

**Status.** Accepted (2026-10-10). Confirmed on 2026-12-11, when [ADR 9](9-offsite-recovery-bundle.md) was declined.

**Decision.** There is no off-site copy. PBS, the host config backups and the app data share one USB disk.

**Why.** Configuration is rebuilt from the repo, the Immich originals also live in a cloud copy, and
other media can be downloaded again. Nothing on the disk is critical. What only that disk holds is
Immich's database (albums, faces) and the app data.

**Cost.** Losing the disk, or the house, loses that data. [ADR 9](9-offsite-recovery-bundle.md) would have covered it and was declined.
