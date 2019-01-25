`
$ **glxinfo | egrep -i 'device|memory'**

    Device: NVC1 (0xf00)

    Video memory: 2031MB

    Unified memory: no
`
`
$ **sudo lshw -C display**

  *-display                 

       description: VGA compatible controller

       product: GF108 [GeForce GT 630]

       vendor: NVIDIA Corporation

       physical id: 0

       bus info: pci@0000:01:00.0

       version: a1

       width: 64 bits

       clock: 33MHz

       capabilities: pm msi pciexpress vga_controller bus_master cap_list rom

       configuration: driver=nouveau latency=0

       resources: irq:30 memory:fd000000-fdffffff memory:c0000000-cfffffff memory:d0000000-d1ffffff

       ioport:e000(size=128) memory:fe000000-fe07ffff
`