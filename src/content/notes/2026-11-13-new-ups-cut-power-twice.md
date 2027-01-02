---
title: "A brand new UPS cut power to the cluster twice on its first evening"
date: 2026-11-13
status: WORKS
nextStep: "Test the replacement once, on purpose, in a quiet hour: pull its wall plug and watch every host shut itself down in order."
tags: [homelab, power, proxmox]
draft: false
---

The UPS was new. On its first evening, November 12, it cut its battery
outlets twice, at about 17:50 and again at 18:25, with no beep and no
warning. Everything on the battery side went down hard both times: the
three Proxmox nodes and the NAS. The old M720s was on a wall outlet in the
same room and stayed up through both, which is how I know the power from
the street never failed. The UPS just decided to stop.

What it cost:

- Every storage replica on the second k3s node failed at once, and the
  three volumes that only keep one copy (a Postgres database, a model
  cache, Prometheus) came back *faulted*. Longhorn salvaged all three on
  the next boot and nothing was lost, which is a sentence I got to write
  because of the cluster and not because of me.
- The NAS took the cuts on a single old disk with no second copy. Its data
  volume happened to be unmounted that night for an unrelated reason, so
  nothing was being written. Lucky, not clever.

Here's the part nobody tells you: there were no logs. The UPS keeps no
event history you can read over USB. The NAS was set up as a *network UPS
slave* pointing at `0.0.0.0`, so it ignored the USB cable plugged straight
into it, and its own event log lives on the data volume that was
unmounted. The Proxmox journals just stop mid-line. At 18:37 I moved
everything to the surge-only outlets, which skip the battery completely.

A replacement went in the next day, a CyberPower CP1500AVRLCD3. This time
its USB cable goes to the NAS, the NAS actually listens to it, and it
shares the readings over the network (NUT, port 3493) so every host knows
when to shut down cleanly. Clean shutdowns don't fault anything. Hard cuts
do, and they find the one-copy volumes first.
