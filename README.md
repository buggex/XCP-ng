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
xe pci-disable-dom0-access uuid=97ea98c7-6b7c-cfa5-efce-1dbd57f133cc
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:0a:00.0)"
```

### NVIDIA Gefore RTX 3090
```
xe pci-disable-dom0-access uuid=124e0077-de6f-912f-6ea4-93ab103f4739
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:41:00.0)(0000:41:00.1)"
```

### All
```
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:0a:00.0)(0000:41:00.0)(0000:41:00.1)"
```
