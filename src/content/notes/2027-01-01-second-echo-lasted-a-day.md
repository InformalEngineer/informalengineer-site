---
title: "The second Echo worked for about a day, then it crackled and died"
date: 2027-01-01
status: ABANDONED
nextStep: "One Echo for now. If there is a next one, the wires come off before the case closes."
tags: [homelab, voice, hardware]
---

After the Echo Show became Woodhouse, I wanted a second room. I already
had a 2017 Echo (the fabric cylinder, model XC56PY), so nothing to buy.

This one has no USB socket at all. Its USB lines are three tiny pads on
the amplifier board, right under the bottom plate, four T10 screws in. I
tried a 3D printed pogo-pin plug first, then on December 31 I soldered
three wires straight to the pads. I skipped the multimeter and the voltage
checks. I want to be clear that I skipped them. The lead worked first
time, the unlock payload took on the second try, and an image built for
this exact Echo had come out on December 24. It joined Home Assistant,
answered to "Okay Woodhouse", and worked.

Then I unplugged it and plugged it back in. It got very hot, it crackled,
it was on the Wi-Fi for two minutes, and at 19:13 it dropped off for good.
With the wires off and the ribbon cable reseated it still crackled, showed
no light, and never came up on the network or on USB again.

The cause isn't known. The main suspect is the loose wires touching
something inside, because I had been told to leave them on, covered and
tucked in, and that's what I did. So the rule for next time:

- Desolder the wires as soon as the flash is done, before the case closes.
- Measure for shorts before power goes back in.

It came out of the lab on January 1, with its own row on the Removed
page. The unlock and the image both worked, so everything is written down
for the day there are two again. Cost of the experiment: one old Echo I
already owned, and an evening.
