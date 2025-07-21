### Tags
```
"Plugin": "flashrom"
"UpdateError": "/dev/mem mmap failed: Operation not permitted"

```
## Summary:

On recent kernels, 5.8 or later, the default I/O memory access policy for user‑space is set to strict. This removes the flashrom plugins access to /dev/mem, which it needs to write to the SPI.

## 
Solution:
* Set iomem=relaxed on kernel commandline

Debian-based distro's
```
sudo sed -i 's/quiet/quiet iomem=relaxed/g' /etc/default/grub
sudo update-grub
```

Fedora
```
sudo sed -i 's/quiet/quiet iomem=relaxed/g' /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Arch
```
sudo sed -i 's/quiet/quiet iomem=relaxed/g' /etc/default/grub
sudo grub-mkconfig -o /boot/grub/grub.cfg
```