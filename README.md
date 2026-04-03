# Scaffolding Camera Controller — XIAO ESP32-S3 Sense

Standalone always-on camera module for monitoring a UR5e scaffolding assembly end-effector. Runs on a **Seeed Studio XIAO ESP32-S3 Sense** in its own housing, powered from the tool's 3.3 V rail.

## Behaviour

On power-up the firmware:

1. Initialises the OV2640 camera (320×240 JPEG, double-buffered in PSRAM)
2. Connects to a preconfigured WiFi network
3. Advertises **camera-one.local** via mDNS
4. Serves two HTTP endpoints on port 80:
   - `/capture` — single JPEG snapshot
   - `/stream` — continuous MJPEG stream

There is no command interface. The camera runs unattended once powered.

## Building & Uploading

```powershell
# Build
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run

# Upload (adjust COM port as needed)
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run --target upload --upload-port COM5
```

## Scripts

| Script | Purpose |
|---|---|
| `scripts/camera_debug.py` | Serial reset + endpoint smoke test |
| `scripts/camera_viewer.py` | Live OpenCV MJPEG viewer |

## Related

This camera module is part of the scaffolding tool system. The main tool controller firmware lives in a separate repository: **scaffolding_tool_controller_xiao**.
