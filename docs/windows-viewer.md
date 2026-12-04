# P60 Windows Viewer Guide

Use YiliphotonViewer to see live P60 point clouds, record a capture, and replay it on a Windows PC with Ethernet. This ROGERSENSE guide covers the `YiliphotonViewer_1.1.7_setup.exe` installer.

## 1. Connect the P60 and configure Windows

1. Connect and power the sensor using the supplied harness and matching power supply. Follow [Connect the sensor](quick-start.md#1-connect-the-sensor).
2. Open **Control Panel** → **Network and Internet** → **Network and Sharing Center** → **Change adapter settings**.
3. Right-click the Ethernet adapter connected to the P60, choose **Properties**, then open **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following IP address**. If your unit uses the documented factory configuration, use these settings on a direct connection:

   | Setting | Documented factory configuration |
   | --- | --- |
   | Sensor mode and IP | Broadcast, `192.168.1.100` |
   | Windows Ethernet IPv4 address | `192.168.1.10` as an example, if unused |
   | Windows subnet mask | `255.255.255.0` |
   | Viewer LiDAR UDP port | `8899` |

   In broadcast mode, assign the PC an unused address on the sensor's subnet. In unicast mode, the PC's Ethernet address must match the destination IP configured on the sensor. Use the settings supplied with your unit if they differ from the table.

## 2. Install the viewer and open a live stream

1. Download and run [`YiliphotonViewer_1.1.7_setup.exe`](../tools/windows/yiliphotonviewer/README.md), choose an installation folder, and finish setup.
2. Open YiliphotonViewer. Select **Sensor Stream** and choose the P60 correction profile.
3. If the sensor uses a custom UDP port, open the advanced settings in **Sensor Configuration**, set **LIDAR Port** to the configured value, and click **OK**.
4. Check that the 3D view shows a live point cloud. Use **Color Controls** to color points by intensity if needed.

## 3. Record and replay a PCAP

1. While viewing a live stream, click **Record** to start a `.pcap` capture. Click **Record** again to stop.
2. Click **Capture File** and select the saved PCAP. Use the playback controls to play, pause, or step through frames.
3. To export offline data, use **File → Save As** and select an available format such as CSV or PCD.

## If no points appear

| Check | What to verify |
| --- | --- |
| Ethernet link | The P60 is powered and the connected Windows Ethernet adapter reports a link. |
| IPv4 address | The PC uses a unique address on the correct subnet in broadcast mode, or the configured destination address in unicast mode. |
| UDP port and firewall | The viewer port matches the sensor. If permitted, allow the viewer or the required inbound UDP port on the sensor-facing network profile. |
| Correction profile | **P60-Correction** is selected. |

If you need to change sensor-side network settings, use **Tools → Set Device IP...**. Record the current settings first. After **Apply & Save**, power-cycle the sensor, then update the PC and viewer settings as needed.
