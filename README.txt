FiberSense Plugin Tools - version 1.3.4 (QGIS 4.0 or newer)
===========================================================

Install: QGIS > Plugins > Manage and Install Plugins > Settings > Add
  Name: FiberSense
  URL:  https://raw.githubusercontent.com/Pasaltran/FSTools/main/plugins.xml?nocache=1
Then search "FiberSense" under All and install "FiberSense Toolset".
QGIS 3 users are offered version 0.3.0.

Tools are under Plugins > FiberSense Tools and in the Processing Toolbox > FiberSense.


Heat Map Generation V3
----------------------
Colours a Utility layer (water, gas, ...) by its distance from a Duct / Fiber
layer, and the Duct by its distance from the Utility, in 1 m bands up to the
max offset (1-25 m). Sections beyond the max offset are drawn thin black.
Designed for national-scale networks: the utility is read once and pipes away
from the duct are not geometry-processed.
  Layers must use a projected CRS in metres (see Select Best CRS).
  Several Duct and/or Utility layers can be selected: every Duct x Utility
  pair runs as a batch, each in its own "<Duct> vs <Utility>" layer group,
  plus a Batch summary comparing them.
  Area polygons (optional) + name field: results per area and for
  "Outside all areas".
  Circuit name field (default "name"): circuit efficiency per circuit and per
  layer - utility within each offset / circuit length, as % and Fiber:Utility.
  "Max offset only": one band within the max offset instead of 1 m steps.
  Outputs: heat map layers and results table in the project; with an output
  folder, <Duct>_vs_<Utility>_* GeoPackages, Excel and KMZ (KMZ needs the
  "KML Tools" plugin), and Batch_summary.xlsx for a batch.
  "Include the whole Utility network" off = much smaller output around the duct.

Circuit Overlap Analysis & Selection
------------------------------------
Compares two candidate circuit sets (A and B, e.g. two carriers or design
rounds) and selects whole circuits with as little duplicated coverage as
possible. A circuit is one feature (one fibre path into one port); circuits
are never split or changed.
  Same-corridor tolerance (default 10 m): lines this close share a corridor.
  Always select Set A or Set B (optional), Maximum overlap % (default 20) and
  Minimum unique gain (default 500 m) control the greedy selection.
  Asset layer (optional, e.g. trunk mains): select for asset metres brought
  within the Asset offset instead of circuit length.
  Working CRS (optional): blank = the layers' CRS if projected in metres,
  otherwise the UTM zone of the data. Layers are reprojected in memory only.
  Overlapping pairs % (default 40): an A-B pair is listed when one circuit has
  that share of its own length along exactly ONE circuit of the other set.
  Pairs are numbered Overlap #1, #2, ... each with three features: Circuit A,
  Circuit B and the Overlap itself.
  Exchanges (optional points) + radius (default 250 m): shared corridor that
  touches an exchange is labelled Exchange lead-in, the rest Mid-route.
  Outputs: Circuits layer (selected, pick order, gain, overlap %, partner,
  best match, exchange lead-in, reject_reason), Overlapping circuit pairs,
  Shared corridor segments (off by default), Overlapping pairs and Summary tables, optional Excel.

Circuit Port Optimisation (Concatenate & Eliminate)
---------------------------------------------------
Reduces the sensing-unit ports a set of circuits needs and shows what each
decision costs in asset (e.g. trunk main) coverage.
  Circuit Set A / B (B optional), label, name field, exchange field and/or
  exchange points (exchange nearest a free circuit end, within the radius).
  Asset layer + sensing offset (default 10 m).
  Order: concatenate then eliminate (default) or eliminate then concatenate.
  Concatenate: circuits from the same exchange share one port; each runs out
  and back except the longest, within the loss budget (default 0.35 dB/km,
  10 dB, plus a loss per extra joint).
  Eliminate: drop the port with the least unique coverage, re-measure, repeat
  below the minimum (default 2,000 m; blank = rank only, nothing dropped).
  Outputs: Circuits with decision (styled), Asset coverage lost (lines),
  Ranking (worst first, coverage lost if dropped down to each row), Summary,
  optional Excel.

Circuit Efficiency V2
---------------------
Generates offsets for multiple circuits against a utility layer and reports
how efficiently the circuits cover it. "Detailed Efficiency" needs GRASS
(QGIS 4 on macOS does not bundle GRASS: install GRASS 8.4 into /Applications).

POI Lookup Assets
-----------------
Takes a LAT, LON point and generates a PDF map of features around the point.
  LAT, LON Coordinate: separated by a space or comma (required).
  Map Scale: 50-100 is a good start; larger numbers zoom out; minimum 10.
  Append LAT LON / Append Map Scale: add these to the output filename.
  Output PDF File: path and base file name for the PDF.

Select Best CRS
---------------
Selects the projected CRS with the least distortion for a given layer.

Circuit and Splice Builder
--------------------------
Builds and validates circuit routes and splice tables.

Thames tools
------------
Vector Subset Export by Polygon; Join DMA sections into DMA areas.
