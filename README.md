# WRIA 13 Middle Deschutes Landowner Outreach Prioritization Viewer

A static web page that shows scored parcels on a map. No server and no build step. It runs on GitHub Pages and opens behind a password.

Live page: https://alex-spsseg.github.io/wria13_MiddleDeschutesLandownerPrioritizationModel/

## Folder layout

    index.html                 the viewer
    assets/lock_background.jpg photo behind the password screen
    assets/logo.png            logo on the password screen
    assets/logo_small.png      small logo in the map header
    data/parcels.geojson       scored parcels, encrypted (see below)
    data/overlays.geojson      public map context layers and parcel outlines
    data/rasters.json          list of raster pictures, if any
    data/rasters/              raster pictures, if any

Export_Viewer_Data.py and the toolbox stay on the work computer. They do not need to be pushed.

## Update the data

1. Rerun the toolbox tools so the scored feature class has the new scores and ranks.
2. In a notebook in the project, run Export_Viewer_Data.py with %run. Check the CONFIG at the top of the script first, especially the scored parcel feature class name.
3. The script asks for the passphrase twice. Use a long phrase. It is never written to a file and is never stored in this repository.
4. Read the log. It reports how many parcels were written, how many river frontage rows joined, how many parcels got a current use, and how many other parcels were added to the grey outline layer.
5. Commit and push the data folder in GitHub Desktop. The site updates in a minute or two.

## What is public and what is protected

Public, readable by anyone who finds the repository:
- data/overlays.geojson: map context layers (CMZ boundary, floodway, channel, centerline) and parcel outlines. Parcel outlines carry the parcel number only, no owner.
- index.html and the pictures in assets and data/rasters.

Protected:
- data/parcels.geojson is encrypted in the browser with AES 256 and a key made from the passphrase. It holds the parcel numbers, scores, ranks, metrics and owner names. Without the passphrase it cannot be read.
- The export script refuses to write owner names unless the file is encrypted.

Never committed to this repository:
- The passphrase.
- Notes, outreach status and saved stars. These stay in the browser of each person. If someone connects the "Save automatically to file" option on the Notes tab, they are written to a file that person chooses. Keep that file on a shared drive, not in this repository.

Anyone with the passphrase can see owner names and download the Excel file, which contains owner names and any notes. Share the passphrase only with staff who need it, and change it when staff change.

## Using the viewer

- Pick a scheme (A2 Degraded, A1 Intact, B Floodplain). Click a parcel in the list or on the map.
- Score tab: how each layer counted. Metrics tab: the measured values, with the scheme that uses each one.
- Filters narrow the list. Owners view groups parcels by landowner.
- Weights tries different layer weights live. Nothing is saved.
- Notes tab: dated notes with initials, and an outreach status. Optional automatic saving to a shared file works in Chrome and Edge.
- Map options (Map layers) turns context layers on and off. Grey outlines show other parcels once you zoom in.
- Table and Download Excel give the current list as a sheet.

## If something looks wrong

- Password screen says the file is missing: data/parcels.geojson was not pushed.
- Old view after a push: hard refresh with Ctrl+Shift+R.
- Background or logo missing: check the file names in the assets folder.
- Contact: gis@spsseg.org
