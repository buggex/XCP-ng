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
