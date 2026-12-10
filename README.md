# WRIA 13 Middle Deschutes Landowner Outreach Viewer

A static page that shows scored parcels on a map. No server, no build step.

## Folder layout

    index.html
    Export_Viewer_Data.py     (stays on your computer, you do not need to push it)
    data/parcels.geojson

## Put it on GitHub Pages

1. Create a new repo, for example wria13_outreach_viewer.
2. Upload index.html and the data folder.
3. In the repo go to Settings, then Pages, set the source to the main branch and the root folder.
4. The site appears at https://alex-spsseg.github.io/wria13_outreach_viewer/ after a minute or two.

## Replace the test data with the real data

1. Run tool 3 on Parcel_Metrics_2 so the Score, Rank and Pctl fields exist.
2. In a notebook, run Export_Viewer_Data.py with %run. Set out_file in CONFIG first.
3. Open the geojson in a text editor and search for owner. It should find nothing.
4. Push data/parcels.geojson to the repo.

The yellow test data banner disappears on its own once the file no longer has the test flag.

## What is public

Parcel number, CMZ acres, current use, and the score, rank and percentile for each scheme.
Owner names, willingness records, tiers and outreach order are never exported. Excluded parcels
(public land, trusts) are left out. A repo on GitHub Pages is public even if you never share the link,
so check the geojson before you push it.
