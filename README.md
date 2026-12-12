# operator-arm

The arm64 SD images of the GSM bench (Raspberry Pi 4, Orange Pi 5 family), from **one command**: armbian/build
makes the image, the bench comes from the packages of the PPA.

```sh
sudo add-apt-repository -y ppa:pl4ystore/ppa && sudo apt install operator-arm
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
