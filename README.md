<h1 align="center">Trimble Access - Field Survey and Stakeout Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Trimble Access - GNSS data collection, total station, stakeout, survey field software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Trimble Access on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://jeffreysystems585.github.io/trimble-access/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Trimble Access

Trimble Access is Trimble's field software for survey and construction crews, running on Windows tablets and controllers. It handles GNSS and total station data collection, stakeout, and measurement workflows, connecting field observations to Trimble office software.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 | Intel Core i5 or better |
| RAM | 4 GB | 8 GB |
| Network | GNSS or total station connection | Dual Bluetooth and Wi-Fi |
| Storage | 20 GB free | 40 GB free |
| Display | 1024x768 | 1280x800 or higher |

## Recipes

### Recipe 1: Set up a new job in a project

Create a measurement job so field data lands in the right place.

1. Open Trimble Access and tap **Jobs**, then **New job**.
2. Name the job and pick the folder matching the project.
3. Select the coordinate system and project height in the template.
4. Tap **Create** to open the job in the map.

**Gotcha:** A job created without a template defaults to no coordinate system, so import or set the coordinate system before you measure.

### Recipe 2: Import points for stakeout

Load design points from a CSV or job file before heading out.

1. Go to **Jobs**, select the open job, then tap **Import**.
2. Choose the file source: local folder, USB drive, or cloud sync.
3. Pick the file, then map columns to point name, northing, easting, and elevation.
4. Confirm units and tap **Import** to add the points to the job.

**Gotcha:** Column order and delimiter must match the import mapping exactly, or coordinates will swap northing and easting.

### Recipe 3: Connect a GNSS receiver over Bluetooth
​
Pair the receiver so the software reads corrections and positions.

1. Power on the GNSS receiver and enable Bluetooth.
2. In **Instrument**, tap **Connect** and select the receiver model.
3. Choose the paired device from the Bluetooth list and enter the PIN if prompted.
4. Confirm fix status on the map before measuring.

**Gotcha:** Connecting a receiver with a stale base configuration can show float only, so verify the correction source before stakeout.

### Recipe 4: Stake out a point with cut and fill
​
Locate a design point and read the deviation from design elevation.

1. Tap **Stakeout**, then **Points**, and select the target point.
2. Choose the display: map, compass, or cut and fill.
3. Walk to the position until the horizontal arrows center.
4. Read the cut/fill value and mark the point when within tolerance.

**Gotcha:** A point staked with the wrong antenna height offsets every reading, so check the stored height before measuring.

### Recipe 5: Collect a topographic survey

Record positions and codes for features across the site.

1. From the map, tap **Measure** and select **Point**.
2. Enter the feature code and tap **Store** to record the point.
3. Repeat for each feature, switching to **Continuous** for linework.
4. Tap **End** when the feature is complete to close the string.

**Gotcha:** Continuous measurement left running past the last vertex continues into the next feature unless you end the line explicitly.

### Recipe 6: Export field data for the office

Send the finished job to the office in a usable format.

1. Open **Jobs**, select the job, then tap **Export**.
2. Choose the export format (CSV, JobXML, or LandXML).
3. Select the destination folder or cloud sync target.
4. Tap **Export** and confirm the file count.

**Gotcha:** LandXML exports drop codes unless the code table is attached, so confirm the code table before exporting.

## FAQ

### How do I switch between a total station and a GNSS receiver in the same job?

Tap **Instrument**, disconnect the active device, then connect the other device. The job keeps both point sets, but measure points are stored under the instrument that was active at the time.

### Can I measure with a total station without entering a backsight?

No. A total station setup requires an occupy point and a backsight or resection. Selecting a station setup with a missing backsight will not resolve orientation.

### Where does Trimble Access store its job files on the tablet?

Job files live in the Trimble Access projects folder on the device storage. Use the Jobs dialog to browse, and confirm the folder when syncing to a cloud service.

### What happens if a coordinated system is changed after points are measured?
​
Existing measured points keep their stored grid coordinates. New points after the change are reduced with the new system, so mixed-system jobs should be checked before export.
​
## Notes

Trimble Access is a product of Trimble Inc. Windows is a trademark of Microsoft Corporation. All other product names and trademarks are the property of their respective owners.

<!-- m:ce67c8c805 -->

