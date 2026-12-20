# operator-arm

The arm64 SD images of the GSM bench (Raspberry Pi 4, Orange Pi 5 family), from **one command**: armbian/build
makes the image, the bench comes from the packages of the PPA.

The packages are in the apt repository of c54x.org (Ubuntu 24.04; « the PPA » below: it replaces the
Launchpad PPA `ppa:pl4ystore/ppa`, see [osmo-ppa](https://github.com/bbaranoff/osmo-ppa)).

```sh
sudo curl -fsSL https://c54x.org/git/api/packages/c54x/debian/repository.key -o /etc/apt/keyrings/c54x.asc
echo "deb [signed-by=/etc/apt/keyrings/c54x.asc] https://c54x.org/git/api/packages/c54x/debian noble main" | sudo tee /etc/apt/sources.list.d/c54x.list
sudo apt update && sudo apt install operator-arm
operator-arm check                           # the machine: git, disk (50 GB), Docker or Ubuntu jammy/noble, root
operator-arm boards                          # rpi4, opi5, all
sudo operator-arm dsp --board rpi4b          # dsp | grgsm | full (default) -> ./arm/images/*.img*
sudo operator-arm full --board opi5          # one image per Orange Pi 5 board, one after the other
operator-arm --dry-run                       # the steps, nothing is done
osmo-build-arm ...                           # the same command (exec operator-arm), under the name of osmo-operator's build-armbian.sh
```

| profile | metapackage in the image |
|---|---|
| `dsp` | `operator-dsp`: the bench with the emulated C54x DSP |
| `grgsm` | `operator-grgsm`: the gr-gsm layer 1, no DSP |
| `full` | `operator-full`: both, and every module of the PPA |

## How

`operator-arm` checks the machine, then calls **`operator-full arm PROFILE --board B`** for each board
([operator-full](https://github.com/bbaranoff/operator-full)), which runs the build module's
`compile.sh CIBLE=arm` ([build](https://github.com/bbaranoff/build)): armbian/build, and in the image the
profile's metapackage from the PPA. A package with no arm64 build in the PPA is compiled in the image: long.
Then it writes `SHA256SUMS`.

`ARMBIAN_BRANCH` (current), `ARMBIAN_REF` (main), `ARMBIAN_OPTS`: passed to armbian/build.
The `operator-full` command: the one in the `PATH` (package `operator-dsp`), else `$OPERATOR_FULL`, else a
clone of operator-full in `~/.cache/operator-arm`.

## CI

`.github/workflows/operator-arm.yml`: at each push the command checked (shellcheck, dry runs) and the package
built; by hand (`gh workflow run operator-arm -f profil=dsp -f board=rpi4b`) the image, kept as an artifact.

The live amd64 ISO: [operator-iso](https://github.com/bbaranoff/operator-iso).

## c54x-pi-banc: the bench of this PC for a postmarketOS Pi

The Raspberry Pi 4 pmOS image of [c54x.org](https://c54x.org/rpi/) cannot hold a call on its own emulated bench. Its AT modem (apk `c54x-modem-banc`) plays instead the bench of a PC: `sudo apt install c54x-pi-banc` on the PC that runs the bench (operator-dsp), then

```
sudo c54x-pi-banc cle                       # prints this PC's key
# on the Pi:  sudo c54x-modem-banc-cle "<the key>"
#             /etc/c54x/modem-banc.conf : OSMO_MS_MSISDN=<this bench's mobile, e.g. 200101>, OSMO_SMPP_HOST=<this PC's LAN address>
sudo c54x-pi-banc pi user@<the Pi's address>   # the service, at every boot
```

The tunnel leaves from the PC (`ssh -N -R`): the bench's control ports (osmo-bsc, mobile and osmo-msc VTYs, Asterisk AMI) have no password; they stay on the PC's 127.0.0.1 and appear only on the Pi's 127.0.0.1, with a key restricted on the Pi to those ports. The Pi then shows the 2G bars, places GNOME Calls calls (the voice stays on the PC's bench) and sends/receives SMS (SMPP on the LAN).
