  [MMIO]    | [IRQ]  | description
------------|--------|----------------
 0xbf060000 | 30     | USB 0 (EHCI)
 0xbf070000 | 31     | USB 1 (EHCI)


## Registers

```
> rw bf060000 0x100
bf060000: 0680fb04 00000001 00000001 00000008 80070710 00000710 00000000 00000000
bf060020: 01000020 00010011 00000006 00000001 00000100 00000000 00000000 00000000
bf060040: 00080b00 00001080 00000000 00000000 00000000 00000000 00000000 00000000
bf060060: 00001010 00020000 00000000 00000000 00000000 00000000 00000000 00000000
bf060080: 00000001 0c000000 00000000 00000000 00000000 00000000 00000000 00000000
bf0600a0: 00000000 00200f20 00000003 00000000 00000000 00000000 00000000 00000000
bf0600c0: 00800080 00000000 00000000 00000000 00000000 00000000 00000000 00000000
```

- EHCI capability registers start at +0x20
- EHCI operation registers start at +0x40


### PORTSC extension bits

 bits  | name  | description
-------|-------|------------------------------------------------------------------
 27:26 | speed | USB speed (0: Full Speed, 1: Low Speed, 2: High Speed, 3: disconnected)



## References

- [OSDev page about EHCI](https://wiki.osdev.org/EHCI)
- [Linux EHCI register definitions](https://elixir.bootlin.com/linux/v2.6.39.4/source/include/linux/usb/ehci_def.h#L22)
