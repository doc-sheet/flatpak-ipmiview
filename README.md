# How to

1. Install flatpak-builder
2.
```
flatpak-builder --user --install --force-clean --install-deps-from=flathub --sandbox /tmp/ipmiview-build com.supermicro.IPMIView.yml 
```
3.
```
flatpak run com.supermicro.IPMIView
```
