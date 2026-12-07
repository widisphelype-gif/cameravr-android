# CameraVR build notes

## Build target

This repository builds an Android debug APK for a phone using its rear camera. It does not require or read gyroscope data.

## Implemented in the current Android source

- CameraX rear-camera frame analysis.
- MediaPipe Hand Landmarker configured for up to two hands and 21 landmarks per hand.
- 2D landmark skeleton overlay with colored lines and joint points.
- OpenGL ES VR Box side-by-side lens compositor and a single-view mode.
- Optional JPEG frame streaming to the desktop receiver over TCP.
- GitHub Actions workflow builds `app-debug.apk` and uploads it as the `CameraVR-debug-apk` artifact.

## Not implemented in this repository yet

- Gesture-based pinch controls for moving, resizing, or closing floating windows.
- 3D holographic panels anchored in physical space.
- Spatial 3D audio.
- Real-world surface detection and virtual shadows.
- True stereoscopic depth: both VR Box eyes currently display the same camera frame.

## Download the APK

Open the repository's Actions tab, select the latest successful `Android APK` run, and download the `CameraVR-debug-apk` artifact. Extract the ZIP to obtain `app-debug.apk`.

This is a debug build. Install it on a compatible Android phone and grant camera permission when prompted.
