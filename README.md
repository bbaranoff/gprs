# gprs

2G data of the bench: PCU, SGSN, GGSN and the internet APN.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmo-pcu, osmo-sgsn, osmo-ggsn.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/gprs`), `make deb`, the PPA.

## Files (18)

| file | from osmo-operator |
|---|---|
| `configs/gprs/modem-gprs.cfg` | same path |
| `configs/gprs/osmo-bsc-bts2-egprs.frag` | same path |
| `configs/gprs/osmo-bts-virtual-gprs.cfg` | same path |
| `configs/gprs/osmo-pcu-gprs.cfg` | same path |
| `configs/osmo-ggsn.cfg` | same path |
| `configs/osmo-pcu.cfg` | same path |
| `configs/osmo-sgsn.cfg` | same path |
| `network/apn-nat.sh` | same path |
| `network/pcu-socket.sh` | same path |
| `operateur/run_modules/15-apn0.sh` | same path |
| `operateur/run_modules/16-ggsn.sh` | same path |
| `operateur/run_modules/17-sgsn.sh` | same path |
| `operateur/run_modules/18-pcu.sh` | same path |
| `operateur/run_modules/61-sidecar-pcu.sh` | same path |
| `operateur/run_modules/71-modem-gprs.sh` | same path |
| `patches/osmocom-bb-firmware-gprs.patch` | same path |
| `scripts/egprs-dsp.sh` | same path |
| `services/osmo-egprs-dsp.service` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
