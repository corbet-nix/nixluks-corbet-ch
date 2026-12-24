# nixluks

nixluks declares which LUKS2 volumes a Linux host opens after boot, in what
order, and provides matching header-backup and drift-verification tooling.
It is a NixOS module and a system-manager module built from the same file. It
does not create, format, modify, or erase volumes, and it never handles a
passphrase itself.

## What it does

The module renders `/etc/crypttab` entries and a serial `after=` chain over
systemd's own `systemd-cryptsetup@<name>.service` units. The chain fixes the
order in which volumes are opened, so the first passphrase entered is cached
in the kernel keyring and later volumes in the set open from that cache. The
ordering is the only mechanism the module adds; the password cache is
systemd's.

Declared metadata is non-secret: which device is a LUKS2 volume (by
`/dev/disk/by-id`, `/dev/disk/by-uuid`, or `/dev/disk/by-partlabel`), the
mapper name, the unlock order, the unlock stance (`raiseMode`), optional
header-backup destinations, and the expected public header shape that
`cryptsetup luksDump` reports without a passphrase.

The module exports three tools: `nixluks-unlock` raises the storage target
and surfaces pending passphrase prompts; `nixluks-backup-headers` copies each
declared volume's header to its declared destination; `nixluks-verify`
compares live header metadata against the declaration.

This repository generalises the serial-unlock-with-keyring-cache mechanism
from the sibling `nixnas` project. It is one of a family of `nix*` repositories
that each own one concern of a NixOS fleet.

## Options

### Module options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixluks.enable` | bool | `false` | Enable the module. |
| `nixluks.volumes` | attribute set of submodules | `{ }` | Volumes this host knows about, keyed by mapper name. |
| `nixluks.raiseMode` | enum `"cold"` or `"preopened"` | `"cold"` | Whether declared volumes start locked and are raised on demand, or are already open when stage 2 starts. |
| `nixluks.headerBackup.schedule` | null or string | `null` | systemd `OnCalendar=` cadence for running `nixluks-backup-headers`; `null` disables the timer. |
| `nixluks.verify.enable` | bool | `true` | Install and run `nixluks-verify` (boot-time service and CLI tool). |
| `nixluks.tpm2.installTooling` | bool | `false` | Put `tpm2-tools` on `PATH`. Installs tooling only and enrolls nothing. |
| `nixluks.archPackages` | list of strings, read-only | `[ ]`, or `[ "cryptsetup" ]` (plus `"tpm2-tools"` when `tpm2.installTooling` is set) when the module is active | Pacman package names an Arch host must install itself. |
| `nixluks.aurPackages` | list of strings, read-only | `[ ]` | AUR package names an Arch host must install itself; always empty. |

### Per-volume options

Set under `nixluks.volumes.<name>`. The attribute name is the mapper name
(`/dev/mapper/<name>`).

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixluks.volumes.<name>.fromDisk` | null or string | `null` | Name of a `nixstorage.disks` entry whose `device` supplies the default for `device`. |
| `nixluks.volumes.<name>.device` | string matching `/dev/disk/by-(id|uuid|partlabel)/.+` | none; required unless resolved through `fromDisk` | The LUKS2 container. |
| `nixluks.volumes.<name>.order` | integer | none; required | Position in the serial unlock chain, lowest first. Ties are broken by volume name. |
| `nixluks.volumes.<name>.role` | null or string | `null` | Free-text label printed by `nixluks-verify`; never used in logic. |
| `nixluks.volumes.<name>.manageUnlock` | bool | `true` | Whether the module writes this volume's crypttab line and puts it in the unlock chain. Set `false` for header backup and verification only. |
| `nixluks.volumes.<name>.initrdUnlock.enable` | bool | `false` | Open this volume in the initrd via `nixosModules.initrd`. Requires `nixluks.raiseMode = "preopened"`. |
| `nixluks.volumes.<name>.initrdUnlock.critical` | bool | `false` | When the volume is initrd-unlocked, wait indefinitely for the backing device (`x-systemd.device-timeout=0`) instead of using a finite timeout. |
| `nixluks.volumes.<name>.initrdUnlock.timeoutSec` | unsigned integer | `45` | Finite device wait, in seconds, for a non-critical initrd-unlocked volume. |
| `nixluks.volumes.<name>.headerBackup.destination` | null or path | `null` | Where `nixluks-backup-headers` writes this volume's header backup; `null` disables backup for the volume. |

### Expected header shape

Set under `nixluks.volumes.<name>.expect`. Each field is optional; `null`
means the check is skipped.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixluks.volumes.<name>.expect.cipher` | null or string | `null` | Expected cipher spec reported by `cryptsetup luksDump --dump-json-metadata`. |
| `nixluks.volumes.<name>.expect.slotCount` | null or positive integer | `null` | Expected number of occupied keyslots. |
| `nixluks.volumes.<name>.expect.kdf` | null or enum `"argon2id"`, `"argon2i"`, `"pbkdf2"` | `null` | Expected KDF used by every occupied keyslot. |

### Build-time assertions

The module fails evaluation when a volume name contains characters outside
letters, digits, `_`, `.`, and `-`; when a header-backup destination resolves
under `/tmp`, `/var/tmp`, or `/dev/shm`; when two unlock-managed volumes share
an `order` value; when two volumes name the same resolved device; when
`fromDisk` names an entry absent from `nixstorage.disks`; or when a volume
sets `initrdUnlock.enable = true` while `raiseMode` is not `"preopened"`.

## Usage

The flake exposes `nixosModules.default` (alias `nixosModules.nixluks`),
`nixosModules.initrd` (NixOS only), `systemManagerModules.default` (alias
`systemManagerModules.nixluks`), `lib.devicePathType`, `checks`, and
`formatter`. It has no `packages` output.

```nix
{
  inputs.nixluks.url = "github:corbet-nix/nixluks-corbet-ch";
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs, nixluks, ... }: {
    nixosConfigurations.host-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        nixluks.nixosModules.default
        {
          nixluks = {
            enable = true;
            raiseMode = "cold";

            volumes = {
              archive0 = {
                device = "/dev/disk/by-uuid/00000000-0000-0000-0000-000000000000";
                order = 1;
                role = "archive";
                headerBackup.destination = "/mnt/vault/luks-header-backups/archive0.img";
                expect = {
                  cipher = "aes-xts-plain64";
                  slotCount = 1;
                  kdf = "argon2id";
                };
              };
              archive1 = {
                device = "/dev/disk/by-id/ata-EXAMPLE";
                order = 2;
              };
            };
          };
        }
      ];
    };
  };
}
```

On a non-NixOS host managed by system-manager, import the same module through
the system-manager output:

```nix
imports = [ inputs.nixluks.systemManagerModules.default ];
```

To open selected volumes in the initrd instead, also import
`nixluks.nixosModules.initrd`, enable the per-volume flag, and set the host
stance accordingly:

```nix
modules = [
  nixluks.nixosModules.default
  nixluks.nixosModules.initrd
  {
    nixluks.raiseMode = "preopened";
    nixluks.volumes.root.initrdUnlock = {
      enable = true;
      critical = true;
    };
  }
];
```

## Tools and units

| Output | Installed when | Purpose |
|---|---|---|
| `nixluks-unlock` | Any volume is declared | Starts `nixluks-storage.target` and services pending passphrase prompts on the terminal. |
| `nixluks-backup-headers` | At least one volume declares `headerBackup.destination` | Writes `cryptsetup luksHeaderBackup` output for each such volume to its destination. |
| `nixluks-verify` | `nixluks.verify.enable = true` (default) | Reads live header metadata and compares it with `expect.*`. |

The module renders `systemd-cryptsetup@<name>` drop-ins with the serial
`after=` chain, a `nixluks-storage.target`, a `nixluks-verify` oneshot
service (when verification is enabled), and `nixluks-backup-headers` service
and timer units when `headerBackup.schedule` is set and at least one
destination exists.

On the system-manager backend, `nixluks.archPackages` publishes pacman names
for the host's own package manager; the module only publishes the list and
does not install it. `/etc/crypttab` is written only when at least one volume
has `manageUnlock = true`.

## Integration with sibling repositories

Flake inputs:

| Input | Used for |
|---|---|
| `nixpkgs` | Checks, library, and package definitions. The module takes `pkgs` from the consuming evaluation. |
| `system-manager` | Backend-parity evaluation checks. The exported module does not reference it. |

`nixnas` lists this repository as an input. The module reads a sibling
`nixstorage.disks` table defensively through `config.nixstorage.disks or { }`
to resolve `fromDisk`, but nixluks does not import nixstorage and has no
build-time dependency on it. Related family repositories include `nixnas`,
`nixvault`, `nixfs`, `nixboot`, `nixrescue`, and `nixdeploy`, each owning a
different concern; nixluks remains usable without any of them.

## Checks and tests

Two outputs of `checks.<system>` and one test on demand:

| Check | Kind | What it verifies |
|---|---|---|
| `eval-tests` | Eval-time | Option failures (`device`, `order`, duplicate order, duplicate device, unsafe backup destination, bad volume name, unknown `fromDisk`), declared-order chaining, crypttab content, `raiseMode` behaviour, tool installation, `verify.enable`, `archPackages`/`aurPackages`, TPM tooling adding no unit or command, `/etc/crypttab` claimed only when an unlock is managed, backend parity between NixOS and system-manager, and the absence of destructive or enrolling calls in the module's code. |
| `initrd-eval-tests` | Eval-time | `initrdUnlock` option rendering, the `raiseMode = "preopened"` requirement, critical versus non-critical timeout options, exclusion of volumes that did not opt in, and ordering identical to the post-boot chain. |
| `lifecycle-vm-test` | Runtime (`pkgs.testers.nixosTest`) | Opens two loopback-backed LUKS2 volumes with one passphrase prompt, checks the keyring cache serves the second, checks a wrong passphrase fails cleanly, checks `nixluks-verify` detects a hand-added keyslot with a different KDF, and checks a header backup is a valid, readable LUKS2 header. Also checks that one wrongly permissioned backup destination does not block backups for other volumes. |

`lifecycle-vm-test` starts a virtual machine and is not in `checks`: it is in
`lib.checkSets.on-demand.<system>`, which neither `nix flake check` nor a CI job builds. By hand:
`nix build .#lib.checkSets.on-demand.x86_64-linux.lifecycle-vm-test`. A push therefore does not check the unlock chain it proves.

The other checks are wired into `nix flake check`. CI selects a check set from
`.ci/ccid.toml` (`native` and `list` for the verify job; `all-systems` for the
manual heavy job) and runs it with `.ci/run-cached.sh`.

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Flake outputs: modules, `lib.devicePathType`, checks, and formatter. |
| `modules/nixluks.nix` | Options, assertions, crypttab, systemd units, and the three tools. Exported for both backends. |
| `modules/initrd.nix` | NixOS-only module that opens opted-in volumes in the initrd. |
| `lib/device-path.nix` | The by-id/by-uuid/by-partlabel device path type. |
| `checks/default.nix` | Eval-time tests for the base module, plus the runtime test import. |
| `checks/initrd.nix` | Eval-time tests for the initrd module. |
| `checks/lifecycle-vm-test.nix` | `pkgs.testers.nixosTest` runtime harness. |
| `docs/index.md` | Design walkthrough of the serial chain, ordering, ask-password protocol, and verification. |
| `.ci/ccid.toml`, `.ci/run-cached.sh` | CI check selection and runner. |

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
