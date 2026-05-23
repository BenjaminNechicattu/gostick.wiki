# GoStick

Native Linux desktop control using a game controller.

GoStick transforms an Xbox controller into a low-latency desktop input system using native Linux input injection through `evdev` and `uinput`.

---

# Features

## Mouse Control
- Analog cursor movement
- Smooth acceleration curve
- Precision mode
- Native uinput backend
- Wayland compatible

## Mouse Actions
- Left click
- Right click
- Click and drag
- Hold support

## Scrolling
- Vertical scrolling
- Horizontal scrolling
- Native wheel injection

## Keyboard Navigation
- D-pad arrow key control
- Single tap navigation
- Continuous hold navigation

## System Integration
- Native Linux desktop support
- Tray icon support
- Lightweight runtime
- No X11 dependency

---

# Quick Start

## Install

    sudo dpkg -i gostick_amd64.deb

## Run

    gostick

---

# Documentation

- [[Installation]]
- [[Controller Mapping]]
- [[Architecture]]
- [[Development]]
- [[Packaging]]
- [[Troubleshooting]]

---

# Technology Stack

- Go
- evdev
- uinput
- systray
- Linux input subsystem

---

# Philosophy

GoStick is designed to be:

- Linux-native
- low-latency
- lightweight
- hackable
- Wayland compatible
- dependency minimal

Built for desktop control without external automation layers.