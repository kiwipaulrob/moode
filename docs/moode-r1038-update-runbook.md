# moOde r1038 (10.3.8) update runbook — Pi (MoodeNew)

Status at time of writing: fork code finalised on `chore/r1038-merge`
(merge of upstream r1038 + SendSpin fork + Pi-deployed fixes + feat-bit
migration). `sendspin-advanced` fast-forwarded to it. The Pi still runs
moOde 10.3.7 with installer v4.1.12 (pre-keep-device-open) until this
runbook is executed with Paul's go-ahead. Live verification on 10.3.8 is
**pending** — do not claim it until step 5 passes.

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
6. **Only after 5 passes:** update README Requirements to
   "Live-verified on moOde 10.3.8" (date + installer result), remove the
   "not yet live-verified" note, commit + push.

## Rollback

- moOde package downgrade is not a supported path; rollback = reinstall
  10.3.7 in place, pull the pre-r1038 fork head (`88a7bfb3`), re-run
  installer `--force`, reboot. The DB feat-bitmask migration is
  one-way in practice (old code reads 524288 as unknown) — on rollback,
  manually set the mask back (clear 524288, set 262144) or re-run the
  old installer, which ORs 262144 but will not clear 524288.
- Keep-device-open stays `0` throughout, so the 8.0.0 client is
  unaffected by rollback.
