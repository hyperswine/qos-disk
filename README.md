# Disk

A QOS desktop app: the disk's statistics: generation, records, free space, the journal.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.5) and imports only the public
`qos/desktop` and `qos/ui` modules.

Permissions (`qos.toml`): `"/sys/disk" = "read"`. A job outside them is refused with a
message saying what to add.

```sh
qos build                                       # build/disk.qa
qos disk create data/test.disk                  # once
qos disk add data/test.disk build/disk.qa       # installs /apps/disk.qa
qos run data/test.disk
```

Keys: R reads again; arrows and the wheel scroll.

## Scripting

Scripts around this project (build, test, release and other tooling) are written in [Sol](https://github.com/hyperswine/fprisc), the scripting language of the FP-RISC toolchain, and run with `sol script.sol`. Write new scripts in Sol only: no new Bash or Python scripts.
