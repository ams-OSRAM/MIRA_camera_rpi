# Mira Image Sensors: Software Guide

### [← Back to Main Page](/README.md)

---

## Overview

Mira image sensors feature a standard **MIPI CSI-2 camera interface**, ensuring broad compatibility with various platforms:

- **Single Board Computers**: Raspberry Pi, NXP i.MX
- **Microprocessors**: Qualcomm, STM32MP
- **Microcontrollers**: ESP32-P4

This guide focuses on Raspberry Pi setup, though the V4L2 Linux driver is compatible with most Linux devices.

---

## Requirements

To operate a Mira camera board with your Raspberry Pi, you'll need:

1. **Mira V4L2 Driver** - Kernel module for hardware communication
2. **Libcamera Framework** - ISP (Image Signal Processor) framework with Mira support

---

## Setup Instructions

### Step 1: Prepare Your SD Card

1. Download the latest [Raspberry Pi OS 64-bit](https://www.raspberrypi.com/software/operating-systems/)
2. Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to flash your SD card (**recommended**)
   - Configure OS settings during flashing:
     - User credentials
     - WiFi network
     - SSH access
     - USB gadget mode (if needed)
3. Insert the SD card and boot your Raspberry Pi

#### Connect over USB (optional)

With USB gadget mode, the Pi appears as a network adapter on your PC. It needs [rpi-usb-gadget](https://github.com/raspberrypi/rpi-usb-gadget) on the Pi. If you did not enable it in Imager, run `sudo rpi-usb-gadget on` and reboot.

Keep the Pi in shared mode, so it always has the same address. Otherwise it can switch to client mode and lose the USB connection:

```bash
sudo systemctl disable --now rpi-usb-gadget-ics
sudo reboot
```

Connect the PC to the USB-C port of a Pi 4 or Pi 5. The Pi is then at `10.12.194.1`, or `<hostname>.local`:

```bash
ssh <user>@10.12.194.1
```

On the PC:
- Set the USB network adapter to automatic (DHCP), with Internet Connection Sharing off.
- On Windows, install the Raspberry Pi RNDIS driver from the [rpi-usb-gadget releases](https://github.com/raspberrypi/rpi-usb-gadget/releases) if the adapter does not appear.
- Turn off any VPN if the connection does not work.

---

### Step 2: Install the Kernel Module and Device Tree

Install the tools and the kernel headers for the running kernel:

```bash
sudo apt update
sudo apt install -y git dkms device-tree-compiler linux-headers-$(uname -r)
```

Then choose your sensor model:

- **Mira220**: [Linux Driver & Installation Guide](https://github.com/ams-OSRAM/mira220_v4l2_driver)
- **Mira050 / Mira016**: [Linux Driver & Installation Guide](https://github.com/ams-OSRAM/mira050_016_v4l2_driver) (one driver for both sensors)

Clone the driver repository and follow the steps in its README. For example, for Mira050 / Mira016:

```bash
cd ~
git clone https://github.com/ams-OSRAM/mira050_016_v4l2_driver.git
cd mira050_016_v4l2_driver
sudo ./dkms-install.sh     # driver, rebuilt automatically after kernel updates
make dtbo
sudo make install_dtbo     # device tree overlays
```

> 💡 **Mira220**: Raspberry Pi OS already ships a Mira220 driver (kernel 6.12 and later), so `dtoverlay=mira220` works without building anything. Build the driver from [mira220_v4l2_driver](https://github.com/ams-OSRAM/mira220_v4l2_driver) only if you need a newer version than the one in your kernel.

#### Enable the Overlay

Add the overlay for your sensor to `/boot/firmware/config.txt` and reboot:

```bash
echo "dtoverlay=mira050" | sudo tee -a /boot/firmware/config.txt   # or mira016, mira220
sudo reboot
```

Add `,cam0` (for example `dtoverlay=mira050,cam0`) if the camera is connected to the CAM0 port. See the driver README for the other overlay options.

---

### Step 3: Build Libcamera

Libcamera is the ISP framework that works alongside the V4L2 driver to process camera data.

#### Install Libcam Dependencies

```bash
# Remove existing camera packages
sudo apt remove --purge libcamera-dev

# Install build dependencies
sudo apt install -y libboost-dev libgnutls28-dev openssl libtiff-dev pybind11-dev
sudo apt install -y qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5
sudo apt install -y meson cmake python3-yaml python3-ply
sudo apt install -y libglib2.0-dev libgstreamer-plugins-base1.0-dev
```

#### Clone and Build Libcamera

```bash
# Clone the Mira-enabled libcamera fork
cd ~
git clone https://github.com/ams-OSRAM/libcamera.git
cd libcamera

# Configure the build
meson setup build --buildtype=release \
  -Dpipelines=rpi/vc4,rpi/pisp \
  -Dipas=rpi/vc4,rpi/pisp \
  -Dv4l2=enabled \
  -Dgstreamer=enabled \
  -Dtest=false \
  -Dlc-compliance=disabled \
  -Dcam=disabled \
  -Dqcam=disabled \
  -Ddocumentation=disabled \
  -Dpycamera=enabled

# Compile and install
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

---

### Step 4: Rebuild rpicam-apps

The `rpicam-apps` that ship with Raspberry Pi OS are linked against the stock libcamera. Rebuild them so they use the Mira-enabled libcamera installed above.

```bash
# Install build dependencies
sudo apt install -y libboost-program-options-dev libdrm-dev libexif-dev
sudo apt install -y libjpeg-dev libpng-dev libepoxy-dev ninja-build

# Clone, build and install
cd ~
git clone https://github.com/raspberrypi/rpicam-apps.git
cd rpicam-apps
meson setup build -Denable_libav=disabled -Denable_drm=enabled -Denable_egl=enabled -Denable_qt=enabled -Denable_opencv=disabled -Denable_tflite=disabled -Denable_hailo=disabled
meson compile -C build
sudo meson install -C build
sudo ldconfig
```

#### Test Your Setup

```bash
rpicam-hello
```

If successful, you should see a live camera preview on your display.

---

### Step 5: Install the Picam-web Viewer (optional)

[Picam-web](https://github.com/phili-b/picam-web) is a camera viewer for evaluating sensors on a Raspberry Pi. It runs a web UI on the Pi, so you can view and control the camera from a browser on any PC on the same network: live preview, controls, sensor modes, raw/DNG downloads, histogram, ROIs and noise measurements. It also has an HTTP API and a Python API (`picam_client`).

```bash
sudo mkdir -p /opt/picam_viewer
curl -fL https://github.com/phili-b/picam-web/releases/latest/download/picam-web.tar.gz | sudo tar -xz -C /opt/picam_viewer --strip-components=1
sudo /opt/picam_viewer/install.sh
```

Then open `http://raspberrypi.local/` in a browser. See the [Picam-web README](https://github.com/phili-b/picam-web) for details.

---

## Python

[picamera2](https://github.com/raspberrypi/picamera2) comes with Raspberry Pi OS and works with the libcamera built above. If you use a virtual environment, create it with `--system-site-packages` so it can see picamera2 and libcamera:

```bash
python3 -m venv ~/.venv --system-site-packages
source ~/.venv/bin/activate
```

Capture an image:

```python
from picamera2 import Picamera2

picam2 = Picamera2()
picam2.start()
picam2.capture_file("test.jpg")
picam2.stop()
```

---

## Troubleshooting

### Camera Not Detected

- Verify the ribbon cable is properly seated in both the camera and Raspberry Pi connectors
- Check that `/boot/firmware/config.txt` contains the `dtoverlay=` line for your sensor, then reboot
- List the cameras libcamera sees: `rpicam-hello --list-cameras`
- Confirm the driver loaded correctly: `dmesg | grep mira`

### Build Errors

- Ensure all dependencies are installed
- Try updating your system first: `sudo apt update && sudo apt upgrade`
- Check for adequate disk space: `df -h`

### Python Import Errors

- Ensure the virtual environment has `--system-site-packages` enabled
- Check libcamera installation: `ldconfig -p | grep libcamera`

---

## Additional Resources

- [Raspberry Pi Camera Documentation](https://www.raspberrypi.com/documentation/accessories/camera.html)
- [Libcamera Documentation](https://libcamera.org/docs/)
- [V4L2 Documentation](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html)

---

## Support

For issues specific to Mira sensors, please visit:
- [indie Semiconductor GitHub Organization](https://github.com/ams-OSRAM)
- The issue tracker of the driver repository for your sensor: [Mira220](https://github.com/ams-OSRAM/mira220_v4l2_driver/issues), [Mira050 / Mira016](https://github.com/ams-OSRAM/mira050_016_v4l2_driver/issues)

---

*Last updated: November 2026*
