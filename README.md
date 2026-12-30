# thingino-linux

Linux kernels for the cameras supported by [thingino](https://github.com/themactep/thingino-firmware).

This branch holds only this file. Each kernel is on its own branch:

| Branch | Kernel | SoCs |
|---|---|---|
| [`ingenic-7.4`](../../tree/ingenic-7.4) | mainline Linux 7.4 | Ingenic T10, T20, T21, T23, T30, T31, T32, T33, T40, T41, A1 |
| [`sigmastar-infinity6c-5.10`](../../tree/sigmastar-infinity6c-5.10) | Linux 5.10.61 with the vendor BSP | SigmaStar Infinity6C |
| [`novatek-na51055-4.19.91`](../../tree/novatek-na51055-4.19.91) | Linux 4.19.91, vendor tree | Novatek NA51055 |

The 3.10 and 4.4 kernels for Ingenic SoCs are in
[gtxaspec/thingino-linux](https://github.com/gtxaspec/thingino-linux).

## ingenic-7.4

One branch for all supported Ingenic families, XBurst1 and XBurst2: mainline Linux
with the Ingenic SoC support on top, as separate commits with their full history.

- Default configs: `arch/mips/configs/ingenic_<soc>_defconfig`
- Device trees: `arch/mips/boot/dts/ingenic/`
- Camera pipeline (ISP, encoder, audio) modules for this kernel:
  [thingino/ingenic-sdk](https://github.com/thingino/ingenic-sdk), directory `7.x`

Building it on its own, with a little-endian MIPS toolchain:

```sh
git clone --depth 1 -b ingenic-7.4 https://github.com/thingino/thingino-linux
cd thingino-linux
make ARCH=mips CROSS_COMPILE=mipsel-linux- ingenic_t31_defconfig
make ARCH=mips CROSS_COMPILE=mipsel-linux- uImage modules
```

The full history is large, so use `--depth 1` or `--single-branch` unless you need it.

## Use in thingino

thingino does not follow these branches. It pins an exact commit per platform in
[`kernels/`](https://github.com/themactep/thingino-firmware/tree/master/kernels), so a
new commit here reaches the cameras only when the pin is moved. The SigmaStar and
Novatek kernels must match prebuilt vendor modules; do not rebase those branches.

## Contributing

- Base changes on the branch of the platform, not on `main`.
- One logical change per commit. For `ingenic-7.4`, follow the kernel's own rules:
  `scripts/checkpatch.pl` clean, and device tree bindings for new hardware.
- Say in the pull request which SoC and board you tested on.

## License

GPL-2.0, as the Linux kernel. See `COPYING` in each kernel branch.
