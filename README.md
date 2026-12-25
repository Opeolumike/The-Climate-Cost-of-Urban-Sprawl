# The Climate Cost of Urban Sprawl within the Exeter-Cranbrook Corridor

This study examined how land surface temperature changed alongside new suburban development between Exeter and Cranbrook in Devon, South-West England. It was produced for the Environmental Remote Sensing module (GEOM180) of the MSc Geographical Information Science at the University of Exeter (April 2026).

## Question

Did land surface temperature rise more where new development replaced farmland than in established urban areas or in farmland, once elevation and slope were held comparable?

## Data

| Dataset | Resolution | Role |
|---|---|---|
| Harmonized Sentinel-2 MSI, Level-2A (European Space Agency) | 10 m | NDVI and NDBI change detection |
| Dynamic World V1 (Google) | 10 m | Built-up probability filter |
| National LiDAR Programme Composite DSM and DTM, 2022 (Environment Agency) | 1 m | Structural validation through a normalised DSM |
| Landsat 8 and 9, Level 2, Collection 2 (USGS) | 30 m | Land Surface Temperature |
| SRTM Digital Elevation Model (NASA, USGS, JPL-Caltech) | 30 m | Topographic normalisation |

## Method

1. Compared a baseline epoch (2016 to 2018) with a current epoch (2023 to 2025). The pandemic years 2019 to 2022 were left out to avoid their anomalous traffic and construction patterns.
2. Classified a pixel as new sprawl only where vegetation fell (change in NDVI below -0.1) and built-up surface rose (change in NDBI above 0.1) at the same time.
3. Kept only pixels with a Dynamic World built-up probability above 0.5, which removes ploughed and bare fields that look built-up to the optical indices.
4. Checked the sprawl mask against a LiDAR normalised DSM to test whether the flagged pixels correspond to standing buildings.
5. Built summer (April to October) median Land Surface Temperature composites from Landsat 8 and 9, with clouds and shadows masked.
6. Compared temperature change across three zones on comparable terrain (elevation below 100 m and slope below 5 degrees): farmland (control), the established Exeter centre (old core) and the new Cranbrook development (test).

## Key findings

- New development between 2018 and 2025 was concentrated in the east of the corridor, around Cranbrook.
- Of the 2,872 sprawl pixels, 52.8% stood 2 m or higher, with a median height of 2.38 m, consistent with low-rise housing. The rest were likely to be new roads and driveways, or construction finished after the 2022 LiDAR flights.
- The median land surface temperature rose by about 4°C in Cranbrook, against about 2.8°C in Exeter's centre and about 1.8°C in farmland. The larger rise was consistent with new impervious surfaces adding to surface heating, but the design could not rule out other local causes.
- On the map of change in median land surface temperature between the two epochs, the largest increases at individual 30 m pixels, close to 10°C, appeared in and around the new Cranbrook housing and along the main roads connecting it. These are single-pixel values, not area averages.
- Land surface temperature tended to fall with distance from Exeter's centre, but the relationship was weak and the points were widely scattered, so it explained little of the variation.

## Limitations

- Land surface temperature is the temperature of the ground and roofs seen from above, not the air temperature people experience.
- The 30 m thermal pixels averaged out street-level extremes.
- The 2022 LiDAR did not cover the 2023 to 2025 building phases, and flat surfaces such as roads could not pass a height test.
- Dynamic World is a machine-learning product and carries its own classification uncertainty.

**Data Download Instructions**

Because of their size, the two LiDAR rasters required to run Script 2 are archived on Zenodo:

- `Exeter_Cranbrook_DSM_1m.tif`
- `Exeter_Cranbrook_DTM_1m.tif`

Download them from https://doi.org/10.5281/zenodo.25633112

Both rasters were downloaded from the Environment Agency National LiDAR Programme 2022 composites, using the study area boundary (`Study_Area_Boundary_WGS84.geojson`) to select the area. They are shared under the Open Government Licence v3.0.

---

### Setup Instructions
Depending on your environment, please follow the specific setup instructions below before running the scripts.


#### Option A: Local Jupyter Notebook
If you are running this script locally on your own machine:

**1. Install Dependencies**
Ensure you have the required packages installed in your Conda environment. It is also recommended to install these using Conda to prevent conflicts with other packages:
```bash
conda install -c conda-forge rasterio geemap earthengine-api numpy matplotlib seaborn
```
**2. Data Placement**

Please ensure the following files are placed directly into the same working directory as the scripts:

- Study_Area_Boundary_WGS84.geojson
- Exeter_Cranbrook_DSM_1m.tif
- Exeter_Cranbrook_DTM_1m.tif


#### Option B: Google Colab
If you are using Google Colab, create two new cells immediately after each script's header.

**1. Install Dependencies**

*For Script 1:*
Cell 1:  Install these extra packages (Others are pre-installed):
```bash
%pip install rasterio geemap
```
*For Script 2:*
Cell 1:  Install rasterio (Others are pre-installed):
```bash
%pip install rasterio
```

**2. Mount Google Drive**

Upload the three files to a folder in your Google Drive. Preferably, name the folder the same name you will define when exporting the Geotiff files from Google Earth Engine's task bar.

Cell 2 (in both scripts): Run
```bash
from google.colab import drive
drive.mount('/content/drive')
```

**3. Update the file path in the scripts to point to the Drive folder** - 
```bash
BASE_DIR = "/content/drive/MyDrive/Folder_Name/"
```
**Remember to change the "Folder_Name" to the exact Google Drive folder name**.

**4. Data Placement**

Ensure the three files are placed directly in the same directory as the scripts (the Drive folder).

## Run Order: ##
Regardless of your environment, execute the notebook in this exact order: 
1. Run **`Exeter_Cranbrook_Project_Script1.ipynb`** first. This will process the raw datasets and generate the intermediate files required for the next phase.
2. Then, run **`Exeter_Cranbrook_Project_Script2.ipynb`**.

### PLEASE NOTE ###
### Local Jupyter Notebook Option
After running Script 1, you will need to download the exported `Validated_Sprawl_Mask_10m.tif` file from the Google Drive folder into your local working directory before running Script 2.

### Google Colab Option
If you set the folder as described above, all the results, including the Geotiffs and images generated will be automatically saved to the same Google Drive folder. This means you can run Script 2 without moving files around. However, before you run `Exeter_Cranbrook_Project_Script2.ipynb`, wait till the first output (`Validated_Sprawl_Mask_10m.tif`) has been saved to the Drive folder from the GEE taskbar.
