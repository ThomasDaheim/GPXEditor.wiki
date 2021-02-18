# File

![](https://www.feuster.com/thomas/GPXEditor/FileMenu_1.jpg)

Besides standard file handling functions it also allows editing of the [Preferences](https://github.com/ThomasDaheim/GPXEditor/wiki/Preferences).

# Structure

Manipulation of GPX structure:

* Merge Files
* Merge selected items
* Delete selected items
* Invert selected items

Those actions are also available via context menu.

# Values

Access to a Distribution Viewer for

* Speed
* Distance to previous
* Elevation
* Elevation difference to previous
* Slope

and to a Statistics page showing various averages and extreme values for the selected GPX file.

# Algorithms

Access to a number of algorithms that can manipulate a GPF file or item:

* Check track: Find "specialties" of Garmin GPX measuring (e.g. large jumps at the beginning of a file due to incorrect start point determination)
* Fix track: Remove those "specialties"
* Stationaries: Find blocks of GPX points without major change in location (e.g. due to a lunch break) and optionally replace them by a single center point
* Reduce using the algorithm selected in [Preferences](https://github.com/ThomasDaheim/GPXEditor/wiki/Preferences)

# Elevation

Access to functions around elevation data:

* Assign Elevation: Assign (missing) elevation values to waypoints using algorithm & data selected in [Preferences](https://github.com/ThomasDaheim/GPXEditor/wiki/Preferences)
* Elevation for Coordinate
* Show SRTM data: Show SRTM data in a 3d viewer

# Map

Save current map as png