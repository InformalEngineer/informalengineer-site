---
title: "Removed seven apps I wasn't using, one of them held zero workflows"
date: 2026-12-22
status: SHIPPED
nextStep: "Paperless stays parked until the storage split, then it either gets a tested upgrade or joins the Removed page."
tags: [homelab, kubernetes, cleanup]
---

The lab docs had drifted from the lab. They listed things that were
parked, things I had replaced, and one thing that never existed, so I went
through everything that runs and made a list of what I actually use.
Seven apps didn't make it.

- **n8n**, the automation tool, held **0 workflows**. I installed it on
  September 4 and it sat there for three months looking useful.
- **Matrix**, a private chat server, ran from September 29 to December 22.
  31 uploaded files, 2.3 MB in total, deleted from the NAS the same
  day (older snapshots still hold them until June).
- **Bambu Studio**, the 3D printer's slicer streamed into a browser. It
  sends jobs through Bambu's cloud anyway, so the desktop app does the
  exact same thing.
- **Homelable**, a live map of the lab. The map had drifted too, which is
  funny for a map. It's replaced by five diagrams that live in Git and
  change when the lab changes.
- **Memos, Miniflux and Wallabag**, parked at zero replicas since November
  25.

And the one that never existed: the blueprint said Gitea was the
repository of record. Gitea never ran. Flux reads GitHub directly, and it
always has. I filed that away under "documents written before the build".

The useful thing I added is a Removed page. Every tool that was built and
then taken out gets a row: what it did, when it was in the lab, the commit
that removed it, and what data was left behind. So nobody (me) rebuilds
something that was already tried, and a stray link to `chat.` has
somewhere to land.

The one real loss is a phone push for the morning summary, which used to
go through Matrix. ntfy can do that job.
