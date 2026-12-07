# Campground suitability in Hugo, Minnesota

**Brandon McLaurin · University of Redlands, GIS 611 · ArcGIS Pro**

Where does land near Hugo meet two access criteria at once: close to a road and close to a lake? And how much of that land remains after removing public land identified in the study dataset?

| Screening stage | Candidate area |
| :--- | ---: |
| Meets both proximity criteria; lake interiors excluded | **759.59 ha** |
| After removing mapped public land | **744.70 ha** |
| Area removed by the public-land screen | **14.88 ha (1.96%)** |

Area removed was calculated before rounding the two map totals. These are candidate areas in a coursework model, not recommendations to build.

[![Map 3: purple hatching marks areas that pass the road and lake screens and fall outside mapped public land.](maps/03-private-land-screen.png)](maps/03-private-land-screen.png)

## The workflow

1. **Model access.** Buffer roads by 300 m. Buffer lakes by 50 m, 150 m, or 300 m from shore, depending on lake size class. Exclude the lake interiors.
2. **Require both criteria.** Overlay the road and lake buffers, keep only the overlap, and split multipart features into individual polygons.
3. **Check the result.** An early overlay produced 67 polygons because a flag treated some lake-buffer land outside the road buffer as eligible. The original road-buffer ID exposed 34 false positives. Filtering those out left 33 candidate polygons before the public-land screen.
4. **Apply the land-ownership screen.** Remove areas that overlap the supplied public-land layer, then recalculate area from the resulting geometry rather than carrying forward the pre-removal hectares.

## Map sequence

| Map | What to look for |
| :--- | :--- |
| [01 · Road and lake buffers](maps/01-road-lake-buffers.png) | Separate distance rules for roads and lakes. |
| [02 · Candidate areas](maps/02-suitable-areas.png) | Green polygons where the buffers overlap, totaling 759.59 ha. |
| [03 · Public land removed](maps/03-private-land-screen.png) | Purple polygons remaining after subtracting mapped public land, totaling 744.70 ha. |

## Scope and sources

I carried out the buffer and overlay analysis in ArcGIS Pro, checked the candidate features, and created the three layouts. The maps are flattened exports from the original project. The road, lake, and public-land layers were supplied with GIS 611 coursework and aren't included here. ChatGPT assisted with troubleshooting and packaging this portfolio version.

The final map labels the remaining area “private land.” That means outside public land **as mapped in the supplied layer**, not independently verified ownership. Straight-line buffers also don't prove there is a usable road entrance or public shoreline access. A real siting decision would need current parcel and ownership records, zoning, flood or wetland constraints, and site access checks.

[Esri documentation: how Intersect works](https://pro.arcgis.com/en/pro-app/3.6/tool-reference/analysis/how-intersect-analysis-works.htm) describes the overlap operation conceptually; the class workflow used a Union overlay and checked the input feature IDs.
