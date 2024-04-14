libvibrant supports most modern GPUs on X11.

# Wayland support
At this moment, it is not possible to use libvibrant on Wayland, as there is no universal display configuration protocol. See https://github.com/libvibrant/libvibrant/issues/10

# GPU support

## AMD GPUs
- Your card needs to be supported by the AMD Display Code kernel driver

## NVIDIA GPUs
- Currently only the NVIDIA proprietary driver is supported
- Support is handled by libXNVCtrl, which should be bundled with most installations of the driver

## Intel GPUs
- You must be running the modesetting X.Org driver. Please check the documentation of your distribution.

## Confirmed working
- NVIDIA GeForce GTX 660
- Radeon RX 5700 XT
- Radeon RX 5600 XT
- Radeon VII
- Radeon RX Vega 56
- Radeon RX 580
- Radeon RX 470
- Radeon R9 270