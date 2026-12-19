# moOde r1038 (10.3.8) update runbook — Pi (MoodeNew)

Status: **executed and live-verified 2026-12-20.** The Pi was updated
in place 10.3.7 → 10.3.8 (kernel 6.18.65), the fork was pulled to
`b66bf230`, and installer `--force` repaired SendSpin to 19/19 with the
feat-bit migration applied (490487 → 750583; the −2048 versus the plain
migration arithmetic is r1038 dropping the removed Spotify Connect bit).
Verification step 5 passed: services active, `ssp-config.php` HTTP 200
including the Keep device open (DAC) control, `_audioout` still slaves
to camilladsp with the Q150 Spinorama config loaded, no new PHP errors
since the successful boot. Note: the first boot on the new kernel hung
before userspace started (ping OK, no TCP listeners); a physical
power-cycle cleared it and later boots are normal.

## Preconditions

- Pi on moOde 10.3.7, SendSpin working (installer `--check` 19/19).
- Note the Pi clone's position before updating: the r1038 work is pushed
  to `sendspin-advanced`, so `git pull --ff-only` on the Pi brings the
  clone to the new head (this also brings keep-device-open, which the
  10.3.7 deployment never had).
- SendSpin client stays pinned at 8.0.0 by the installer. Do NOT set
  Keep device open to a non-zero value until the installed CLI accepts
  `--keep-device-open` (`sendspin daemon --help` on the Pi). 8.0.0 does
  not offer the flag (verified 2026-12-20: `--help` has no keep option),
  so the default `0` (close on stop) is the only safe value on 8.0.0.
- CamillaDSP note: this session repointed `_audioout`'s ALSA slave to
  camilladsp and left `camilladsp.service` disabled (the ALSA plugin
  spawns camilladsp per stream). A moOde update reinstalls stock ALSA
  confs — after the update, re-check `/etc/alsa/conf.d/_audioout.conf`
  still slaves to camilladsp, or the Q150 Spinorama EQ silently drops
  out of the SendSpin path even though playback still works.

## Steps

1. **Update moOde in place** (System → Check for update, target 10.3.8),
   or the apt path moOde itself offers. Expect stock-file replacement.
2. **Pull the fork on the Pi:**
   `cd /home/kiwipaul/moode && git stash -u` (only if dirty) then
   `git pull --ff-only`.
3. **Repair:** `sudo bash moode-sendspin-installer.sh --check` (expect
   16/19 or worse), then `sudo bash moode-sendspin-installer.sh --force`.
   The feat-bitmask migration runs inside the DB step: legacy bit 262144
   cleared (it now means Soloist), 524288 set. Confirm with
   `moodeutl -q "SELECT value FROM cfg_system WHERE param='feat_bitmask'"`:
   expected = old mask − 262144 + 524288 (for the 2026-12-20 Pi:
   490487 → 752631).
4. **Reboot** (worker loads renderer.php only at startup).
5. **Verify, in order:**
   - `systemctl is-active sendspin mpd mpd2cdspvolume` → all active
   - installer `--check` → 19/19 FULLY installed
   - `curl http://192.168.214.25/ssp-config.php` → 200 **and** grep the
     HTML for integration markers (Keep device open select, version
     rows) — 200 alone is not proof
   - Renderers page shows the SendSpin section (feat bit live)
   - ALSA: `state: RUNNING`, `hw_ptr` advancing ≈ sample-rate frames/sec
   - CamillaDSP still in path (step 0 note): `_audioout` slave +
     `V4-Q150-Spinorama.yml` still the active config
   - SendSpin playback from Music Assistant: sound, no stutter; volume
     knob governs; no new PHP errors in `/var/log/nginx/error.log`
     since the reboot timestamp
6. **Done 2026-12-20:** README updated to live-verified on moOde 10.3.8
   and pushed (see the r1038 changelog entry).

## Rollback

- moOde package downgrade is not a supported path; rollback = reinstall
  10.3.7 in place, pull the pre-r1038 fork head (`88a7bfb3`), re-run
  installer `--force`, reboot. The DB feat-bitmask migration is
  one-way in practice (old code reads 524288 as unknown) — on rollback,
  manually set the mask back (clear 524288, set 262144) or re-run the
  old installer, which ORs 262144 but will not clear 524288.
- Keep-device-open stays `0` throughout, so the 8.0.0 client is
  unaffected by rollback.
