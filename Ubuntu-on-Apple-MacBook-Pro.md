### Swap fn -> ctrl && alt -> cmd keys

https://github.com/free5lot/hid-apple-patched

```
git clone git@github.com:free5lot/hid-apple-patched.git
cd hid-apple-patched
sudo dkms add .
sudo dkms build hid-apple/1.0
sudo dkms install hid-apple/1.0
```

### Driver for the FacetimeHD (Broadcom 1570) PCIe webcam

https://github.com/patjak/bcwc_pcie

```
git clone git@github.com:patjak/bcwc_pcie.git
```

### Touchpad

```
sudo aptitude install xserver-xorg-input-mtrack
```