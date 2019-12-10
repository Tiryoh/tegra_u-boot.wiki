The official document is published [here]( https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Fuboot_guide.html%23).  __This is an unofficial document.__

1. download the L4T source and u-boot source in to the workspace.
For example `/usr/src/nano/Linux_for_Trgra` and `/usr/src/nano/Linux_for_Trgra/sources/u-boot`.

2. Edit the pinmux configuration.
    ```
    vim board/nvidia/p3450-porg/pinmux-config-p3450-porg.h
    ```

3. Build the u-boot binary.
    ```
    make p3450-porg_defconfig
    make DTC=/usr/src/nano/Linux_for_Tegra/kernel/dtc
    ```