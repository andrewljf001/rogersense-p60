# P60 Quick Start

Connect your P60 and verify that it produces a live point cloud. You need the P60, its supplied harness and matching power supply, and a computer with Ethernet. Choose [Windows](#2-windows-viewer) for YiliphotonViewer or [ROS 2](#3-build-and-configure-the-ros-2-driver) for RViz2.

## 1. Connect the sensor

1. With power off, connect the supplied harness to the P60 and connect its Ethernet breakout to the host. The P60 uses 100BASE-T Ethernet.
2. Confirm the supply rating, polarity, and connector against the documentation for your delivered harness. Connect the matching power supply and power on the unit.
3. Configure the Ethernet adapter connected to the P60 using the network settings supplied with your unit. In broadcast mode, give the computer an unused address on the sensor subnet. In unicast mode, use the destination address configured on the sensor.

## 2. Windows viewer

1. Install and open YiliphotonViewer using the [Windows installer](../tools/windows/yiliphotonviewer/README.md).
2. Select **Sensor Stream** and choose **P60-Correction**. If your unit uses a custom UDP port, set **LIDAR Port** to match.
3. Confirm that points appear and refresh in the 3D view. See the [Windows viewer guide](windows-viewer.md) for the Windows IPv4 setup, factory network example, and PCAP recording and replay.

## 3. Build and configure the ROS 2 driver

[Download the ROS 2 driver bundle](../sdk/ros2/lidar_driver_ros2_1.2.1.tar.gz) and confirm it matches your unit. The ROS 2 driver bundle version 1.2.1 documents P60 support on Ubuntu 22.04 with ROS 2 Humble. Its English instructions are in `lidar_driver_ros2/README_EN.md` inside the driver bundle.

Install the dependencies and build the driver workspace as described in that README. In `lidar_driver/config/config.yaml`, set the live sensor input and model. Keep the other settings in the supplied configuration and confirm the UDP ports against your unit.

| Setting | Value |
| --- | --- |
| `common.msg_source` | `1` for a live sensor |
| `common.send_point_cloud_ros` | `true` |
| `lidar[0].driver.lidar_type` | `P60` |

After building, confirm the installed configuration reflects these values.

## 4. View the first point cloud in ROS 2

From the built workspace, with the ROS 2 environment loaded, run:

```bash
source install/setup.bash
ros2 launch lidar_driver start.py
```

In another terminal with the ROS 2 environment loaded, run `rviz2`. Set **Fixed Frame** to `lidar`, add a **PointCloud2** display, and select `/lidar_points`. Confirm that points appear and refresh in the 3D view.

If the display is empty, check Ethernet link, the host and sensor subnets, the configured UDP ports, and the selected model. Confirm that the driver is publishing to `/lidar_points` with `ros2 topic hz /lidar_points`.

For C++ integration, see `lidar_driver_ros2/lidar_driver/src/driver_sdk/README_EN.md` in the supplied bundle. For electrical and mechanical details, see the [P60 product specification](p60-v1.1.pdf).
