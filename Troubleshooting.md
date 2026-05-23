# Troubleshooting

## Tray Icon Missing

Ensure:
- AppIndicator installed
- GTK packages installed
- icon embedded correctly

---

## Permission Denied for uinput

Add user to input group:

    sudo usermod -aG input $USER

Then reboot.

---

## Snap VSCode GTK Errors

Snap-based VSCode terminals can inject incompatible GTK runtime libraries.

Recommended:
- native Ubuntu terminal
- non-snap VSCode installation

---

## Controller Not Found

Verify controller detection:

    ls /dev/input/event*

Check permissions:

    sudo evtest