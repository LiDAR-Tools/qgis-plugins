# LiDAR Tools – QGIS plugin repository

This repository hosts releases of the **LiDAR Tools** QGIS plugin. It adds these
tools to the Processing Toolbox:

- **LiDAR Data Processing**: LAS/LAZ processing with the PDAL and GDAL bundled with QGIS
- **Ellipsoid Height DEM Generator**: ellipsoidal-height DEM for DJI FlightHub 2
- **Regen Survey Flightlines**: AOI polygon to a waypoint mission KMZ, HTML report and optional ellipsoid DEM for DJI FlightHub 2
- **Treetops Survey Flightlines**: treetop orbit waypoint mission KMZ, HTML report and optional ellipsoid DEM
- **Treetops Photo Review**: checks, renames and maps the photos from a Treetops flight, with a photo viewer, contact
  sheets and a report on how well the flight matched its plan
- **Clip Gaussian Splats**: clips and merges DJI Terra 3D Gaussian Splat PLY blocks to an AOI
  polygon, per LOD, with an optional clip of the orthomosaic TIF and optional SOG output via splat-transform (needs Node.js and
  `npm install -g @playcanvas/splat-transform`)

Requires QGIS 3.44 or later.

## Install

1. In QGIS, open **Plugins → Manage and Install Plugins… → Settings**.
2. Click **Add…** and enter:
   - Name: `LiDAR Tools`
   - URL: `https://raw.githubusercontent.com/LiDAR-Tools/qgis-plugins/main/plugins.xml`
3. Click **OK**, then **Reload all repositories**.
4. On the **All** tab, search for **LiDAR Tools** and click **Install Plugin**.

The tools appear in the Processing Toolbox under **LiDAR Tools**. QGIS tells you when
an update is available, and you install it from the **Upgradeable** tab.

## Install without the repository

Download the `lidar_tools.<version>.zip` from the latest
[release](https://github.com/LiDAR-Tools/qgis-plugins/releases/latest), then use
**Plugins → Manage and Install Plugins… → Install from ZIP**. You won't get update
notifications this way.

## Licence

LiDAR Tools is free software under the
[GNU General Public License](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html), version 2
or (at your option) any later version. It comes with **no warranty**. The full text is in the
`LICENSE` file in the plugin zip.

This repository is updated automatically. Please don't edit it by hand.
