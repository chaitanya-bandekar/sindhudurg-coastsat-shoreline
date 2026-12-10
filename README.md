# Sindhudurg Shoreline Change (CoastSat)

**This project is still in progress.** I have picked the beaches and finished the first full run on Vengurla, up to the transects. I have not done the tide correction or the trends yet, so there are no erosion or accretion rates in this repo yet. I will keep adding to it step by step.

## What I want to find out

How have the sandy beaches of Sindhudurg changed since around 1990? And do different types of beach change in different ways?

I am comparing five types: a long natural beach, a short beach held between man made structures, a narrow sand spit, a beach with a new seawall, and two beaches on either side of the same river mouth.

I am from Sawantwadi, so I know most of these beaches on the ground, not only from satellite images.

## How I am doing it

1. Choose each beach by its natural limits (headlands, river mouths, structures) instead of village names.
2. Download every Landsat 5, 7, 8, 9 and Sentinel 2 image from 1984 to 2026 using [CoastSat](https://github.com/kvos/CoastSat) and Google Earth Engine.
3. Let CoastSat trace the shoreline on each image, then remove cloudy, duplicate and badly positioned images.
4. Check a random sample of the traced shorelines myself before trusting the rest.
5. Measure the shoreline position along transects every 100 m, drawn at right angles to the beach.
6. Correct every shoreline for the tide at the time the image was taken, using the FES2022 tide model and the beach slope.
7. Use only dry season images (October to May) for the long term trend, with confidence intervals. Use the monsoon images to study the yearly cycle.
8. Check the results against dated Google Earth imagery, because there are no field surveys for these beaches.

## The beaches

I checked seven beaches in Google Earth Pro and kept six. Each beach I kept had to answer a different question.

| Beach | Sandy length | Role | Why I kept it |
|---|---|---|---|
| Vengurla | 5,201 m | Reference | Long, straight and natural. No structures on the open beach. |
| Chivla (Malvan) | 1,123 m | Protected | Short curved beach between a rock revetment and a seawall. I want to see if a protected beach behaves differently. |
| Devbag spit | 3,540 m | Vulnerable | Natural sand spit. At its narrowest point there is only 119 m of land between the sea and the Karli River. |
| Shiroda Aravali | 4,285 m | Recently changed | Beach between two river mouths, with a seawall on part of it. I have seen construction there and locals say the sea comes further up than before. It is also the closest beach to the Redi mine. |
| Mithbav | 2,883 m | River mouth pair (south) | Paired with Tambaldeg. Do the two sides of one river mouth change the same way or the opposite way? |
| Tambaldeg | 2,862 m | River mouth pair (north) | The other side of the same river mouth. |
| Kunkeshwar | 1,840 m | Backup | Short beach with a seawall. It asks the same question as Chivla, so I only use it if Chivla does not work out. |

My full screening notes (structures, river mouths, headlands, difficulty and reasons) are in [`site_selection/site_table.csv`](site_selection/site_table.csv). The beach lines I traced are in the same folder as KMZ files.

## What is in this repo

```
site_selection   site table and my traced beach lines (KMZ)
notebooks        00_download_all for all beaches, 01_vengurla_pilot for the first full run
data/<BEACH>     reference shoreline and transects (GeoJSON) and small summary files
```

The satellite images and CoastSat working files are not included. They are too big, and anyone can download them again by running the notebooks.

## Progress

- [x] CoastSat setup and the Narrabeen (Australia) practice example
- [x] Beach screening and selection
- [x] Vengurla: download, shoreline tracing, sample check, cloud filter, 43 transects
- [x] Image downloads for all other beaches
- [ ] Tide correction (FES2022)
- [ ] Trends with uncertainty
- [ ] Validation, maps and write up

## Limitations so far

1. The CoastSat image classifier was trained on an older version of scikit learn (0.22) than the one I use (1.9). It runs fine, but I am noting the mismatch.
2. Landsat 7 images from 2022 onward failed to download for every beach, so those are missing.
3. Before 1990 there are too few Landsat images to use (fewer than 3 per year at Vengurla).

## Tools and credits

CoastSat v3.3 by Kilian Vos: Vos, K., Splinter, K.D., Harley, M.D., Simmons, J.A. and Turner, I.L. (2019). CoastSat: A Google Earth Engine-enabled Python toolkit to extract shorelines from publicly available satellite imagery. *Environmental Modelling & Software*, 122, 104528.

I also used Google Earth Engine, Landsat (USGS/NASA), Sentinel 2 (ESA Copernicus), the FES2022 tide model (AVISO+), Python (geopandas, numpy, matplotlib) and Google Earth Pro.

## AI assistance

I used Claude (Anthropic) as a mentor while learning CoastSat. It explained each step, helped me fix errors, and drafted parts of the notebooks and this README. I ran every step myself, chose the beaches from my own screening and local knowledge, and checked the traced shorelines myself.
