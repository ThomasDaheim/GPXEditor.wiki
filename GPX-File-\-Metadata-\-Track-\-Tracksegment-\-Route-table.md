The file viewer shows everything except the actual waypoints. It also allows for various manipulations of the gpx file / track / tracksegment / route through context sensitive menu:

* Add track / tracksegment / route
* Rename / Save / Save as / Close (file)
* Delete / Delete attributes (track / tracksegment / route)
* Invert / Convert track <-> route (track / tracksegment / route)
* Linestyle (track / route): Opens new dialog to edit all gpx linestyle elements
* Playback (track / tracksegment): Show the track/tracksegment on the map and allows for a playback based on the date time stamps of the waypoints
* Show with SRTM: Opens the SRTM 3d viewer and show the lineitem with the surrounding SRTM data
* Export
* Expand / Collapse all

![](https://www.feuster.com/thomas/GPXEditor/GPXFile_1.jpg)

Whenever selecting a track / tracksegment / route it is shown in the map view.

Multiple select with drag & drop is supported as well. This is also possible between different gpx files.

The following data is shown for each item:

* ID: File or T/S/R plus number for tracks / tracksegments / routes
* Type: File / Track / Sgmnt/ Route per item
* Name: Name of item
* Start: Start time or "---"
* Duration: Overall duration or "---"
* Length: Length in km
* Speed: Speed in km/h
* +dH: Total height uphill in m
* -dH: Total height downhill in m
* Items: No. of items below this one
* Ext.: Icon to indicate that extension data is available, shown as tooltip

Via the "+" column header columns can be selected or de-selected. Also, sorting per column is supported.

Support key combinations:

* CNTRL + C: select items
* CNTRL + X: select & delete items
* SHIFT + DEL: select & delete items
* DEL: delete items
* CNTRL + V: insert clipboard above current position
* INSERT: insert clipboard above current position
* SHIFT + CNTRL + V: insert clipboard below current position
* SHIFT + INSERT: insert clipboard below current position