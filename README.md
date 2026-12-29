# FaceMapping Standalone

FaceMapping Standalone connects a first-generation Kinect directly to an Android phone for rock-face mapping. It displays a live colour 3D point cloud and saves depth and RGB captures for later analysis. After a capture, the app can display plane patches by joint set, an orientation summary, and a stereonet.

[**Download the Android APK**](https://github.com/ahmadmehri/FaceMapping-Kinect-Android/releases/download/v1.0.0-rc17-public.1/FaceMapping-Standalone-1.0.0-rc17-public.1.apk) · [Release notes and APK checksum](https://github.com/ahmadmehri/FaceMapping-Kinect-Android/releases/tag/v1.0.0-rc17-public.1)

For a Windows PC setup, see [FaceMapping Desktop](https://github.com/ahmadmehri/FaceMapping-Kinect-Desktop).

## Field setup

<table>
<tr>
<td align="center" width="50%">
<a href="images/outcrop-field-setup.webp"><img src="images/outcrop-field-setup.webp" alt="Tripod-mounted Kinect and Android phone facing a rock outcrop" width="315"></a><br>
Kinect and smartphone at a natural outcrop
</td>
<td align="center" width="50%">
<a href="images/phone-cloud-view.jpg"><img src="images/phone-cloud-view.jpg" alt="Phone mounted below the Kinect showing a colour-coded point cloud and joint-set table" width="315"></a><br>
Joint-set results displayed on the phone
</td>
</tr>
</table>

## Get started

You need an ARM64 phone running Android 8.0 or later, a USB host (OTG) adapter, and a Kinect v1 with its own 12 V power supply. The study used an Xbox 360 Kinect v1 (model 1414). The bundled numerical libraries use 4 KB memory-page alignment.

1. Open the downloaded APK on your phone and install it.
2. Power the Kinect and connect it to the unlocked phone through the USB host adapter. Open the app, tap **Start Kinect**, grant USB access, and wait for the warm-up.
3. Frame the surface in **Cloud**, **Photo**, or **Depth** view. Tap **Capture** and use **Save capture** to keep the result. For an averaged depth capture, enable **Accumulation** in the capture settings and keep the sensor still.
4. Open **Captures → Export** to save a ZIP containing depth and colour data, point clouds, and analysis results.

## How the app was used in the study

The study *Laboratory and field evaluation of a low-cost depth camera for real-time rock-face mapping* used the app for live acquisition at a laboratory wall, a natural outcrop, and a blasted underground face. Plane and joint-set extraction were evaluated offline against reference models. On-device dip and dip direction depend on the phone’s mounting and heading.

[![Outcrop reference model, plane patches coloured by joint set, and a lower-hemisphere stereonet](images/outcrop-reference-analysis.jpg)](images/outcrop-reference-analysis.jpg)

*Outcrop reference analysis showing the reference model, patches from discontinuity set extraction (DSE), and the corresponding stereonet.*

For a citation or Data availability statement, use the [version-specific release link](https://github.com/ahmadmehri/FaceMapping-Kinect-Android/releases/tag/v1.0.0-rc17-public.1).
