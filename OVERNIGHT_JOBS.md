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
Added 2026-12-05. Taken 2026-12-10/11. DONE 2026-12-11: merged into main in aspen-firmware (11cdca6, 1.0.3-11) and serial_spectrogram (ed14608); branches deleted.
- PROGRESS 2026-12-11: WORKS on 00002, from the laptop (tools/ble_update.py, 181 s) and from the app on the OnePlus
  (Check menu > Update firmware (Bluetooth), 71 s), installed in ~5 s; bad CRC, disconnects and 30-s silence all
  restart on the old firmware. Firmware 1.0.3-10; staging copy goes in upper flash (not SD). Details and limits:
  aspen-firmware docs/firmware_update_over_bluetooth.md.
- Power cut during the install TESTED 2026-12-11 (00002 on the DPS, no cable): stuck as expected, cable reload worked.
- App release 1.6.0+8 (tag app-v1.6.0, ~/Work/aspen-plot-1.6.0.apk) made 2026-12-11. The BLE receive-buffer race found here
  (see the doc) may also cause rare Bluetooth stalls while logging.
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

### Fix the loop() freeze when a phone reconnects at 2000 sps x 4 (Aspen firmware)
Added 2026-12-07. Not started.
- Problem (pre-merge test of 1.0.0-49, 2026-12-05): at 2000x4, loop() froze ~2 s after the phone reconnected (no H lines,
  no STP reply; the ADC thread keeps feeding the watchdog, so the logger never resets). Likely cause: ArduinoBLE 2.1.0's
  HCI `_pendingPkt` count only drops on Number-of-Completed-Packets events, never on disconnect, so full chip buffers at
  the drop make the next connection's reply spin in sendAclPkt inside BLE.poll(). Same code in main.
  Details: firmware_tests/overnight/20261205_0625_premerge-pinout-1049/go_nogo.md (addendum).
- Plan: reset `_pendingPkt` in a disconnect handler (patch in tools/vendor_arduinoble.py, which vendors ArduinoBLE);
  maybe also a loop() heartbeat the watchdog needs, so a frozen loop() resets the logger instead of hanging forever.
- Finish line: tools/ble_phone_connect.sh with disconnect episodes (e.g. `<pattern> 90 20`) at 2000x4 for >= 2 h:
  every reconnect works, 0 missed / 0 dropped on the card; repeat at 100x4 and 200x4 (field rates) to show no harm.
  Reproduce the freeze on the unfixed build first (capture 20261205_200336_2000x4-phonecyc-repro-1049.txt shows it).
- Branch: aspen-firmware off deploy-candidate (or main once merged).
- Needs: bench logger + phone on USB. With two loggers on, each must run 1.0.1-1 or later (own Bluetooth address),
  or the phone may connect to the wrong one; the helper taps the first logger in the app's list.

### Fire infrasound: seasonally fair test on the remaining arrays (fire_infrasound_regional, villarrica)
Added 2026-12-07. Not started.
- State (RESULTS.md section 1c, 2026-11-02): the seasonally fair re-test (scripts/14_seasonal_fair.py; null = another
  year's fires on the same calendar days) passes at I53 (event test p=0.0005, 0.009 without 2019) and is null at DLL,
  I56 and I57. I07 and KZ.KUR were still extracting then.
- Plan: finish the I07/KUR extraction (check logs/; the EarthScope login is in fireinfra/waveforms.py; run under
  scripts/run_guarded.sh, memory is tight), run the same pre-registered seasonally fair tests on them without changing
  the rules, then add the result to RESULTS.md. Read RESULTS.md "next steps" first: more AV arrays, GOES fire power,
  ray tracing are listed there.
- Finish line: a RESULTS.md section saying whether a second array replicates I53, with p-values by the pre-registered
  rules and the placebo check. No new tests invented after looking at the data.
- Branch: fire_infrasound_regional, own branch. Runs on villarrica (the project and its data are there).
- Needs: nothing plugged in; the network for EarthScope downloads.
