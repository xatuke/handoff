# AirPods Linux-Apple Seamless Handoff

Daemon for seamless audio handoff between Linux and Apple using AirPods.

## Requirements

- Qt6 (Core, Bluetooth, DBus)
- PulseAudio or PipeWire
- AirPods paired and connected to Linux

## Install Dependencies

**Arch Linux:**
```bash
sudo pacman -S qt6-base qt6-connectivity cmake make
```

**Debian/Ubuntu:**
```bash
sudo apt install qt6-base-dev libqt6bluetooth6-dev qt6-connectivity-dev cmake build-essential
```

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install qt6-qtbase-devel qt6-qtconnectivity-devel cmake gcc-c++
```

**openSUSE:**
```bash
sudo zypper install qt6-base-devel qt6-connectivity-devel cmake gcc-c++
```

**Gentoo:**
```bash
sudo emerge -av dev-qt/qtbase dev-qt/qtconnectivity dev-util/cmake
```

**Void Linux:**
```bash
sudo xbps-install -S qt6-base-devel qt6-connectivity-devel cmake gcc
```

**NixOS**
Import the overlay and nixosModule and then use the following
```
services.airpods-handoff = {
    enable = true;
    user = "xatuke"; // use your own user or use root idk
    macAddress = "F4:55:6F:E5:1A:AF"; // use your airpods mac address
};
```

## Building

```bash
git clone https://github.com/xatuke/handoff.git
cd handoff && mkdir build && cd build
cmake ..
make
```

## Usage

### Change DeviceID

Change/Set your DeviceID to that of Apple's in `/etc/bluetooth/main.conf` this is something the AirPods cache so you will have to re-pair your airpods.
`DeviceID = bluetooth:004C:0000:0000`

After changing this restart the bluetooth service and remove and re-pair your airpods, you only have to do this once.

```bash
sudo systemctl restart bluetooth
```

```bash
# Get your AirPods MAC address
bluetoothctl devices

# Run the handoff daemon
./airpods-handoff 34:0E:22:49:C4:73
```

Replace `34:0E:22:49:C4:73` with your AirPods Bluetooth MAC address.

## Running at Startup

To run automatically on login:

```bash
# Create systemd user service
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/airpods-handoff.service << EOF
[Unit]
Description=AirPods Linux-Apple Handoff
After=bluetooth.target

[Service]
Type=simple
ExecStartPre=/usr/bin/bluetoothctl connect YOUR_AIRPODS_MAC
ExecStart=/path/to/handoff/build/airpods-handoff YOUR_AIRPODS_MAC
Restart=on-failure

[Install]
WantedBy=default.target
EOF

# Enable and start
systemctl --user enable airpods-handoff
systemctl --user start airpods-handoff

# Check status
systemctl --user status airpods-handoff
```

The `ExecStartPre` line matters: the daemon resolves its PulseAudio card and sink by
matching the AirPods MAC against `pactl list` output (`media/pulseaudio.h`), so when the
AirPods are not actually connected as an audio device, startup logs show
`No sink name, falling back to profile cycling` followed by
`No card name, cannot cycle profiles`, and handoff cannot work.

### Template unit variant

A reader on issue #2 (@Xgames123) shared this template-unit variant, which they use
themselves: the MAC becomes the unit instance and `%i` passes it to the daemon (the same
`<AirPods_MAC_Address>` argument `main()` expects), so getting new AirPods only means
re-enabling with a new instance name instead of editing the service file.

```bash
cat > ~/.config/systemd/user/airpods-handoff@.service << EOF
[Unit]
Description=AirPods Linux-Apple Handoff
After=bluetooth.target

[Service]
Type=simple

ExecStartPre=/usr/bin/bluetoothctl connect %i
ExecStart=/path/to/handoff/build/airpods-handoff %i
Restart=on-failure

[Install]
WantedBy=default.target
EOF

# Enable and start (the MAC attaches directly to the @ as the instance name)
systemctl --user enable airpods-handoff@YOUR_AIRPODS_MAC
systemctl --user start airpods-handoff@YOUR_AIRPODS_MAC
```

## Logs

The app outputs to stdout/stderr. To see logs:

```bash
# If running manually
./airpods-handoff 34:0E:22:49:C4:73

# If running as systemd service
journalctl --user -u airpods-handoff -f
```

## Troubleshooting

**Audio doesn't switch:**
- Check AirPods are connected: `bluetoothctl info YOUR_MAC`
- Verify A2DP profile is active: `pactl list cards | grep -A 50 bluez`
- Check logs for errors

**`No card name` / `No sink name` in the logs** (as reported in issue #2):
- The AirPods are paired but not connected as an audio device: `bluetoothctl connect YOUR_MAC`
- Confirm the bluez card shows up afterwards: `pactl list cards | grep bluez`

**Permission denied:**
- Add user to `bluetooth` group: `sudo usermod -a -G bluetooth $USER`
- Logout and login again

## License

MIT
