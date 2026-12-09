.. SPDX-License-Identifier: GPL-2.0+

i.MX91 9x9 Flux DRAM selection
=============================

Flux and Recovair use ``imx91_9x9_renson_defconfig`` and share the
``CONFIG_TARGET_IMX91_9X9_FLUX`` target. SPL tries ISSI LPDDR4 timing first and
checks the manufacturer ID (MR5) after initialization. If initialization
returns an error or MR5 identifies Alliance memory, SPL resets DDRMIX and
tries the Alliance timing. SPL halts if no supported profile matches.
Inline-ECC builds only include the ISSI profile. SPL does not read or
program the DRAM SKU fuse.

Both products build U-Boot through Yocto and share the ``imx91_flux.env``
environment. Standalone builds are not supported. Before configuring U-Boot,
the ``u-boot-imx_%.bbappend`` recipe in ``meta-rel-arm`` replaces the in-tree
``imx91-9x9-renson.dts`` stub with the board DTS and its companion includes.
The Yocto board DTS supplies the DP83825 RMII mode, pinmux and reference clock
settings used for factory network boot.

The base defconfig enables AHAB, FIT support and ``bootm_ren`` so the factory
NFS boot command does not depend on Yocto fragments for those options.

Yocto may supply separate product-specific Linux device trees. Manufacturing
sets the FIT configuration through the ``fit_conf`` environment variable or
the ``bootm_ren`` command argument.
