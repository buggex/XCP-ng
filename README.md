# XCP-ng
## Pass-Through
https://docs.xcp-ng.org/compute/#pci-passthrough
### List devices
```
xe pci-list
```
### List assignable
```
xl pci-assignable-list
```
### Marvell SATA Controller
```
xe pci-disable-dom0-access uuid=5ee9f3c6-e037-200c-7700-cd7fcdaa54bc
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:0b:00.0)"
```

### NVIDIA Gefore RTX 3090
```
xe pci-disable-dom0-access uuid=124e0077-de6f-912f-6ea4-93ab103f4739
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:41:00.0)(0000:41:00.1)"
```

### All
```
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:0b:00.0)(0000:41:00.0)(0000:41:00.1)"
```
