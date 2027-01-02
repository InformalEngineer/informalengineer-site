---
title: "Moved the NAS off one five-year-old disk and onto RAID 5"
date: 2026-12-28
status: SHIPPED
nextStep: "A week after the cutover, retire the old disk. Until then it stays in bay 2 as the way back."
tags: [homelab, storage, nas]
---

Until December 28, everything on the NAS that isn't a database (media,
photos, documents, the database dumps, the cluster's backups) sat on one
desktop drive with no second copy. A Seagate BarraCuda, the SMR kind, with
about 43,300 power-on hours on it. That's almost five years of spinning.

The fix is three WD Blue 4 TB drives (the CMR kind) in RAID 5, about
7.1 TB usable, in the same QNAP TS-431P. The goal was to move without
changing a single mount in the cluster, so the apps never know the floor
moved under them.

I started out of order, which is the part I would rather leave out. Back
in November I put the three new drives in and pulled the SSD cache out of
bay 4 *before* removing the cache in the NAS settings. The media volume
went unmounted with "Cache Missing", and every app saw an empty 16 MB
share. If you ever run an SSD cache on a QNAP: remove it in the settings
first, then pull the disk.

The actual move:

- The apps kept running off the old disk while the three new ones synced
  overnight.
- The final copy matched the old folder file for file, then the folder
  names were swapped and the apps came back up on the new pool.
- The only downtime was the switch itself, the media apps, photos and
  files were down from about 11 AM until the swap was approved and tested.

Before the move, all three WD drives passed a complete SMART test with
zero bad sectors. The old Seagate was never self-tested once in five
years, which tells you how much attention it was getting.
