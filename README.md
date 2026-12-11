# Precipitation analysis of an Ourika headwater catchment (High Atlas, Morocco)

First step towards a water balance for groundwater recharge estimation.

## Data and method
- CHIRPS daily precipitation (about 5 km resolution), 1991–2025, processed with Google Earth Engine (Python)
- HydroSHEDS level 9 sub-basin (390 km²)
- Daily values summed by month for each pixel, then averaged over the basin

<img width="1190" height="790" alt="Precipitation" src="https://github.com/user-attachments/assets/e70080a1-c78a-4cbc-b963-729145e4f448" />

## Results
- Mean annual precipitation: 737 mm
- About 88% falls between November and April, with a peak in March (about 215 mm)
- Strong interannual variability: about 1,330 mm in 1996 versus about 490 mm in 2023
- 2019–2025 are all below the long-term mean (2025 only slightly)

## Limitations
- Not yet validated against rain gauges
- CHIRPS has uncertainties in mountain terrain, especially for snowfall
- The HydroSHEDS outline (390 km²) only approximates the gauged Ourika catchment (about 500 km²)
- No statistical trend test applied yet

## How to reproduce
1. Create a free non-commercial Google Earth Engine project
2. Open the notebook in Google Colab
3. Replace the project ID with yours and run all cells

## Next step
Add MODIS evapotranspiration and compute P − ET.
