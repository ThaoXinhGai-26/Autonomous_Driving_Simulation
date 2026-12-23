# Autonomous Driving Simulation

This repository contains two standalone, browser-based demonstrations of perception and automatic labeling concepts for autonomous driving. Both are visual simulations built with HTML, CSS, JavaScript, and the Canvas API; they do not use real sensor recordings or implement production perception models.

## Demos

### Multi-Sensor Fusion (Camera + LiDAR + Radar)

The main demo visualizes a bird's-eye view of an ego vehicle and two moving targets. It illustrates how three sensors can contribute complementary information to a 3D label:

- **Camera:** object semantics and a visual bounding box.
- **LiDAR:** a simulated point cloud and geometric position.
- **Radar:** relative-velocity vectors.
- **Fusion:** a bounding box and confidence indicator based on the enabled sensors.

Use the controls to toggle each sensor, switch between daytime, nighttime, and fog, pause the animation, or reset the simulation. The displayed confidence and sensor quality are illustrative values, not measured performance.

Open [`Multi-Sensor Fusion (Camera + LiDAR + Radar)`](<./Multi-Sensor%20Fusion%20(Camera%20%2B%20LiDAR%20%2B%20Radar)>) in a modern browser. This HTML file currently has no `.html` extension.

### Tracking-Based Auto-Labeling

[`tracking_auto_label.html`](./tracking_auto_label.html) shows a ten-frame tracking sequence. A detector creates a bounding box and Track ID, the tracker predicts the object's position during missed detections, and the ID is reused when the object is re-identified. Use **Prev**, **Next**, **Play/Pause**, and **Reset** to move through the sequence.

The point cloud and frame states are generated for this demonstration; no SORT, DeepSORT, ByteTrack, or OC-SORT implementation is included. Those names are examples of commonly used tracking algorithms.

## Run

No dependencies, build step, or backend are required. Open either file directly in a modern desktop browser. If your browser does not render the extensionless fusion file as a webpage, make a local `.html` copy and open that copy:

```bash
cp "Multi-Sensor Fusion (Camera + LiDAR + Radar)" multi_sensor_fusion.html
```

## Repository contents

| File | Description |
| --- | --- |
| `Multi-Sensor Fusion (Camera + LiDAR + Radar)` | Interactive Camera/LiDAR/Radar fusion demo (HTML, extensionless). |
| `tracking_auto_label.html` | Tracking-based auto-labeling sequence demo. |
| `README.md` | Project overview and instructions. |
