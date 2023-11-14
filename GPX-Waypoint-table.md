The waypoint table allows for the manipulation of waypoints through context sensitive menu:

* Selected
  * Invert: Does what it says
  * Delete: Does what it says
  * Replace by center: Find center of selected waypoints and replace all of them with new waypoint in center (useful for e.g. longer breaks that only need on waypoint in the track)
  * Delete attributes: Delete date / name / extension of selected waypoints
  * Interpolate attributes: Calculate date for range using first and last date values
* Highlighted
  * Select
  * Next / Prev
* Insert above / below: insert waypoints from clipboard
* Split below: split into two track segments / routes
* Edit properties: New dialogue to edit all waypoint gpx properties (single or multiple)
* Show with SRTM: 

![](https://www.feuster.com/thomas/GPXEditor/GPXWaypoint_1.jpg)

The following data is shown for each item:

* ID: ID from GPX file viewer + count of waypoint
* Type: File / Track / Sgmnt/ Route per item
* Position: lat / lng of waypoint in format N/S/E/W ddd°mm'ss.ss''
* Date: Timestamp of waypoint or "---"
* Name: Name of item
* Duration: Duration since last waypoint or "---"
* Length: Length in km
* Speed: Speed in km/h
* H: Height above sea level in m
* dH: Height difference to last waypoint in m
* Slope: Slope in %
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