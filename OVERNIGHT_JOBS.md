# Big jobs for unsupervised overnight sessions

Jobs big enough to use up leftover weekly usage, that a session can do without me watching.
A job belongs here if it:
- has a clear finish line (tests, a bench run or a report that says it worked);
- works on its own branch, so nothing reaches main, PyPI or the lab until I review it;
- doesn't need hands on hardware beyond what stays plugged in (bench logger SN 2, a phone on USB);
- can stop partway and leave notes saying where it got to.

When a session takes a job: write the date and branch under it; when it stops, add what's done and what's left.

## Jobs

### Firmware upload over Bluetooth (Aspen firmware + app)
Added 2026-12-05. Not started.
- Goal: the app's "Update firmware" works over Bluetooth, not just the cable.
- Plan: the running firmware receives the new image over Bluetooth (~20-60 s at the 7-25 kB/s measured), saves it on
  the SD card, checks its CRC, then a small copy routine running from RAM writes it over the old firmware and restarts.
  The cable bootloader (SVL) is never touched, so a power failure during the few-second copy only means reloading by
  cable. Upper flash would also hold a second copy, but only while the image stays under 480 KB (now ~460 KB).
- Size: ~1 week of firmware, 1-2 days of app, plus testing. Several overnight sessions.
- Branches: aspen-firmware off ble-commands (or main once merged); app off tabs (or main once merged).
- Rules: must not touch sample timing while logging (upload only while stopped, or prove it doesn't); never erase
  SVL; test the power-cut case on the bench (stop mid-copy, then recover by cable) before calling it done.
- Needs: bench logger + a phone on USB (adb) for end-to-end tests.
