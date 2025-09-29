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
xe pci-disable-dom0-access uuid=81a7f836-f48b-cf62-f541-d89d56b3dd56
/opt/xensource/libexec/xen-cmdline --set-dom0 "xen-pciback.hide=(0000:06:00.0)"
```
