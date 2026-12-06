# Hosts that follow a supply-chain target store

Use this page when a host's image does not come from this project's own
registry. It comes from a **target store**: a registry inside an air-gapped
enclave, filled by a software supply chain.

The supply chain acquires images outside, vets them once, and carries approved
ones across the gap in signed bundles. An import on the target loads each
bundle into the target registry. The sister project
[air-gapped-software-supply-chain](https://github.com/JoeHazurmoney/air-gapped-software-supply-chain)
describes that chain.

This page covers the host side: follow the target registry, upgrade, and roll
back. For hosts that follow this project's own registry, use
[day2.md](day2.md).

```text
 outside                    vetting                  target enclave
 build or mirror  ──▶  scan, approve, sign  ──▶  import-bundle ──▶ target registry
 (image_patch.yml)       (the supply chain)        moves :stable        │
                                                                        ▼
                                        host: bootc upgrade → reboot → check
                                        host: bootc rollback (no new crossing)
```

## What moves upstream

Patch, promote and channel rollback in [day2.md](day2.md) change. The host
steps stay.

| day2.md step | With a target store |
| --- | --- |
| 1. Patch the image (`image_patch.yml`) | Runs outside the enclave, before the crossing. The target never builds. |
| 2. Promote (`image_promote.yml`) | The import does it. It moves `:stable` in the target registry to the newest approved build. Nobody retags by hand on the target. |
| 3. Deploy to hosts | Stays on the host. See [Upgrade](#upgrade). |
| 4. Roll back a host | Stays on the host. See [Roll back](#roll-back). |
| 4. Roll back the channel (`promote_rollback`) | Not available. The fix is a new bundle that carries a good build. |

So the target has one writer: the import. A host only reads.

## What was proven, and on what

The supply chain's lab ran these steps on one pilot host on 2026-11-30. The
host was installed by this project's PXE flow, on the `bootc/server` image. It
then moved to a vendor image (AlmaLinux bootc 10.3) in the target registry. It
upgraded from one build to the next, rolled back, and upgraded again.

Two cases were **not** tried there:

- A host that takes this project's own `bootc/server` image through a crossing.
- The `day2_*.yml` playbooks against a target registry.

This page marks each such step "not tried". The proof and its timings are in
the supply chain's
[upgrade runbook](https://github.com/JoeHazurmoney/air-gapped-software-supply-chain/blob/main/docs/04-runbooks/upgrade-an-image-mode-host.md)
and its
[pilot page](https://github.com/JoeHazurmoney/air-gapped-software-supply-chain/blob/main/docs/03-as-built/09-pilots-and-gate-1.md).

## Before you start

- You need root on the host, and a way to its **console**. The console is your
  way back if a new image does not boot.
- A bundle that carries the image must already be imported. Wait until the
  import has finished, because tags move during an import.
- Know the image's full name in the target registry. This page writes it as
  `<target-registry>/<image>:stable`.
- Have the CA certificate that signed the target registry's TLS certificate.
- Each switch, upgrade and rollback ends in a reboot. Pick a time when the
  host can be down for a few minutes.

## 1. Make the host trust the target registry

Do this first. Without it, `bootc` fails with an unknown-authority error.

The files below must be the **host's own** files in `/etc`. That matters when
the host changes to an image from another source, such as a vendor image.
bootc merges `/etc` at each image change:

- A file you added or changed on the host is kept.
- A file the old image shipped, and you never touched, takes the new image's
  copy. If the new image has no copy, the file is gone.

So a setting that only this project's image provided is lost on a vendor
image. Write these on the host before the switch:

| File | Why the host needs its own copy |
| --- | --- |
| `/etc/containers/certs.d/<target-registry>/ca.crt` | The registry CA for bootc, podman and skopeo. Name the folder with the port, such as `registry.example:5000`. |
| `/etc/pki/ca-trust/source/anchors/<name>.crt` | The same CA for curl and Ansible. Run `update-ca-trust` again once the new image is running. |
| `/etc/ssh/sshd_config.d/<nn>-local.conf` | Your sshd hardening. A vendor image ships its own defaults. |
| `/etc/chrony.conf` | Your time source. A vendor image points at a public pool that an enclave can't reach. |
| `/etc/systemd/system/bootc-fetch-apply-updates.timer` | A mask (`systemctl mask`), so the image's update timer can't reboot the host unplanned. |

Then list what the host owns:

```bash
sudo ostree admin config-diff
```

Every file in the table must be in that list. A file missing from it would be
lost at the next image change.

A vendor image may also lack things this project's image has. The lab's vendor
image had no firewalld and no `bootc-health-check.service`. Check what your
hosts rely on before you switch them.

## 2. Switch once to the target registry's tag

A host installed by this project's PXE flow follows this project's registry.
Point it at the target registry one time:

```bash
sudo bootc switch <target-registry>/<image>:stable
sudo systemctl reboot
```

`bootc switch` pulls the image and stages it. The reboot starts it.

With Ansible, `day2_switch.yml` runs the same switch and reboot:

```bash
ansible-playbook -i inventory/<site> playbooks/day2_switch.yml -l <hosts> \
  -e bootc_lifecycle_switch_ref=<target-registry>/<image>:stable
```

The playbook then waits for `bootc-health-check.service`. Only this project's
images have that unit. On a vendor image, expect that wait to fail, and run
the commands by hand. The playbook was not tried against a target registry.

### Check that the host follows a tag

```bash
sudo bootc status
```

The booted image must read `<target-registry>/<image>:stable`, with a version
and a digest shown beside it.

If the image name itself holds a digest after an `@`, the host follows that
digest. It will never move: `bootc upgrade` rereads the reference the host
follows, and a digest always names the same image.

### Change the reference without changing the image

Sometimes a host already runs the right image but follows the wrong
reference. One case is a host that was switched to a digest. You can rewrite
only the reference, with no pull and no reboot:

```bash
sudo unshare -m sh -c \
  'mount -o remount,rw /sysroot && bootc switch --mutate-in-place <target-registry>/<image>:stable'
```

`bootc switch --mutate-in-place` alone fails on a booted host with "Writing
origin: Read-only file system". `/sysroot` is read-only there. The command
above remounts it read-write inside a private mount namespace, so the host's
own `/sysroot` stays read-only. The lab used this form and it worked.

Run `sudo bootc status` again. The reference is the tag, the booted digest is
unchanged, and nothing is staged.

### A new minor release needs another switch

The supply chain's catalog puts the minor release in the image name, such as
`almalinux-bootc-10.3`. Release 10.4 is then a new repository with its own
`:stable`. A host on the 10.3 tag stays on 10.3.

So each minor release needs one more `bootc switch`. That is on purpose. It
gives each host a control point at each minor release.

## Upgrade

Run this after an import that carries a newer build of your image.

### Check for an update

```bash
sudo bootc upgrade --check
```

This asks the registry whether the tag points at something new. It changes
nothing. With an update, it prints `Update available for:` and the image name,
then a `Version:` line and a `Digest:` line.

Compare that digest with the one the bundle lists for your image. The supply
chain's bundle records it in `resolved.yaml`. If they differ, stop and ask the
target's owner.

### Stage and reboot

```bash
sudo bootc upgrade
sudo systemctl reboot
```

`bootc upgrade` pulls the new image and stages it beside the running one. The
running system does not change until the reboot. In the lab, a 340 MB image
took about 9 seconds to pull, and the reboot about 20 seconds.

If the upgrade fails on a small host, check for an out-of-memory kill:
`sudo journalctl -k -g 'Out of memory|oom-kill'`.

`day2_upgrade.yml` does the same across a fleet, one canary and then batches.
The health-check note in step 2 applies here too. Its
`bootc_lifecycle_expected_digest` option can hold the bundle's digest. Not
tried against a target registry.

### Check it worked

```bash
sudo bootc status
```

Look at three things:

- **Booted image.** It shows the new version and digest.
- **Rollback image.** It shows the build you had before.
- **The tag.** The booted image is still named `...:stable`, so the next
  upgrade works the same way.

Then check that your own services run. If they don't, roll back.

### When the host already has the digest

Sometimes `bootc upgrade` stages an image without a pull. That happens when
the host already holds that digest on disk. The usual cause is an upgrade
straight after a rollback: the newer image sits in the rollback slot.

This is normal. To see whether a pull happened, read bootc's own journal
lines:

```bash
sudo journalctl -t bootc --since "10 minutes ago"
```

A pull shows lines such as `Pulling new image` or `layers needed`. With none,
bootc reused the copy on disk. Use `-t bootc` so the search doesn't match
other tools' log lines.

## Roll back

```bash
sudo bootc rollback
sudo systemctl reboot
```

This makes the previous image the booted one again. It pulls nothing, because
the old image is still on disk. **A rollback needs no new crossing.**

After the reboot, `sudo bootc status` shows the older build booted and the
newer one in the rollback slot. To go forward again, run `sudo bootc upgrade`
and reboot.

`day2_rollback.yml -l <hosts>` does the same with Ansible. Not tried against a
target registry.

Three limits from [day2.md](day2.md) still hold, and one is new:

- Rollback does not undo changes in `/var`, such as a migrated database.
- Only one previous image is kept. Rolling back twice returns you to the newer
  image.
- A vendor image has no automatic rollback. That check lives in this project's
  images. A failed boot needs a person at the console.
- **New:** `:stable` in the target registry still points at the bad build. The
  next `bootc upgrade` stages it again. Leave the host rolled back, keep the
  update timer masked, and report the fault. The fix arrives as a new bundle.

## If the host does not come back

SSH may not return if the new image fails to boot. Use the console.

1. Restart the host and open the boot menu (GRUB). It lists both images.
2. Pick the older entry. It needs no network.
3. Log in and run `sudo bootc rollback`, so the good image is the default.
4. Report what failed.

The lab designed this path and did not exercise it.

## Last resort: reinstall by PXE

A PXE reinstall ([bare-metal-pxe.md](bare-metal-pxe.md)) wipes the host and
installs this project's `bootc/server` image again. The host then follows this
project's registry, not the target registry.

So after a reinstall, do steps 1 and 2 again: write the trust files, then run
the switch.

## What not to do

- Don't point the host at any registry other than the target registry.
- Don't copy an image into the target registry by hand, with `skopeo copy` or
  anything else. Only the import writes to it.
- Don't move `:stable` by hand on the target.
- Don't switch a host to a digest and then expect `bootc upgrade` to move it.
- Don't fix a missing image on the host. The fix is upstream: the image is
  added to the catalog, vetted, and carried in a new bundle.
