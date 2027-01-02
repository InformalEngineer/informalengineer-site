---
title: "Unlocked an Echo Show 5 so it answers to my server instead of Amazon"
date: 2026-12-13
status: WORKS
nextStep: "Phase 2 is the 'ready to watch' announcements, phase 4 is music through Music Assistant."
tags: [homelab, home-assistant, voice]
---

The goal was simple to say. Anyone at home should be able to ask for
something to watch and have it show up, without opening an app or knowing
the media apps exist. The house assistant is called Woodhouse.

The Echo matters more than you'd think. The Echo Show 5 **2nd gen** (2021,
model C76N8S) can still be unlocked over USB. The 3rd gen can't. And
Amazon can patch the unlock away over Wi-Fi, so the first rule is to keep
the thing off Wi-Fi until it's done. The unlock tool also refuses any
bootloader built in 2026 or later, and you can check that date with
`fastboot getvar lk_build_desc` without changing anything.

What it took, on December 12:

- `amonet-cronos` v2.0.2 from the XDA thread, run on the workstation. It
  leaves TWRP 3.7.0 behind.
- LineageOS 18.1 with Kiosk Satellite, so the Echo becomes a Home
  Assistant screen and microphone instead of an Alexa.
- Speech on the cluster: Whisper for speech to text and Piper for the
  voice, one pod, CPU only, about 2 GB of memory for all of it.

The next day it got its own wake word, "Okay Woodhouse". Now "Woodhouse,
ask Seerr to get Severance" requests season one and it starts downloading.

The honest trade-off: fixed phrases are answered inside the house and go
nowhere. Anything free-form goes to a cloud model on zero-retention hosts,
which costs a second or two and a fraction of a cent. I made that call on
purpose and wrote it down with the date (I can always move more of it
inside later). One more thing I learned: a change to the voice pod leaves the
house without voice for about two minutes, so those changes happen when
nobody is asking for anything.
