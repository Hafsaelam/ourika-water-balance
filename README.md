# ourika-water-balance
# Precipitation analysis of an Ourika headwater catchment (High Atlas, Morocco)

First step towards a water balance for groundwater recharge estimation.

## Data and method
- CHIRPS daily precipitation, 1991–2025, processed with Google Earth Engine (Python)
- HydroSHEDS level 9 sub-basin (390 km²)
- Daily values summed by month, then averaged over the basin
<img width="1190" height="790" alt="Precipitation" src="https://github.com/user-attachments/assets/e70080a1-c78a-4cbc-b963-729145e4f448" />


## Results
- Mean annual precipitation: 737 mm
- About 88% falls between November and April, with a peak in March
- Strong interannual variability; 2019–2025 are all below the long-term mean

## Limitations
- Not yet validated against rain gauges
- CHIRPS has uncertainties in mountain terrain, especially for snowfall
- The HydroSHEDS outline only approximates the gauged catchment

## Next step
Add MODIS evapotranspiration and compute P − ET.
