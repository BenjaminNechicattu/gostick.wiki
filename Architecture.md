# Architecture

GoStick uses a modular architecture for maintainability and future GUI expansion.

---

# Project Structure

    cmd/
      gostick/

    internal/
      controller/
      config/
      input/
      runtime/
      state/

    profiles/
    ui/

---

# Components

## controller/

Handles:
- device discovery
- evdev input reading
- controller mappings

---

## input/

Handles:
- mouse movement
- wheel scrolling
- keyboard injection
- drag actions

---

## runtime/

Main application loop and orchestration.

---

## config/

Sensitivity, deadzone, thresholds, and future profile loading.

---

## state/

Shared runtime state.

---

# Backend

GoStick uses:
- evdev
- uinput

No X11 automation tools are required.