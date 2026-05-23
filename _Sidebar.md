# Installation

## Ubuntu / Debian

Install the package:

    sudo dpkg -i gostick_amd64.deb

Fix dependencies if required:

    sudo apt --fix-broken install

---

# Required Packages

Install GTK tray dependencies:

    sudo apt install \
      libayatana-appindicator3-dev \
      libgtk-3-dev

---

# uinput Permissions

Add your user to the input group:

    sudo usermod -aG input $USER

Reboot or relog after this step.

---

# Running GoStick

## Installed Package

    gostick

## Development Mode

    go run ./cmd/gostick