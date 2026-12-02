---
draft: 1
version: 0.1.0
note: very much WIP at the moment
---

# Crossing=* deprecation plan for Miami Dade County Fl:

Go through areas I’ve mapped to silver tier geometry in iD and update geometry and alignment as needed to PWG silver tier (my pass 1 pedestrian) with the new 2026 aerials from the county. Load the same area into JOSM with [Amy Bordenave’s PWG visualizer paint style and tagging preset](https://github.com/lumikeiju/osm-us-pwg) and update tagging of all pedestrian ways to silver tier. Once I finish my JOSM tagging presets, visualizations and validators for my pass system, I also run those for pass 1 (over the whole area). Assuming the [deprecation vote passes](https://wiki.openstreetmap.org/wiki/Proposal:Highway_crossing_cleanup) (which I hope it does), once it ends up in the id tagging schema and that lands in iD and that version is on the main OSM website I will go through and remove `crossing=*` from the above area, if I haven’t finished the silver tier updates described above by the time the crossing deprecation is in iD removing `crossing=*` will be done as part of that work. 
Over the next year I will work on updating the rest of county to PWG silver tier and as I do that I will remove `crossing=*` (assuming the vote passes) from the map within the county. Below I have compiled a set of specific tags and how they will be handled as part of this. 

 - `crossing_ref=zebra` to `crossing:markings=zebra` as `crossing_ref=zebra` doesn’t really exist in the US and was used (at least by me) before `crossing:markings=*` to represent the same information as `crossing:markings=zebra` so should be a clean conversion. Though markings may have changed since it was initially set so spot check if the markings have changed. 
 - `crossing=traffic_signals` to `crossing:signals=yes` (though spot check if things haven’t changed since) as (especially within the area I have also done to silver tier at this point) `crossing=traffic_signals` have been used to mean the same things as `crossing:signals=yes`. It will not be as clear on areas outside of the silver tier area as mapping ofr this is inconsistent outside of this area. Also for mid-block crossings check if a crossing is traffic signals or RRFB.
 - `crossing=uncontrolled`, this one is less straight forward, in the past I was not necessarily looking if a crossings that was already mapped was stop signs or traffic lights so there are probably some crossings currently tagged as `crossing=uncontrolled` that are actually `crossing:signals=yes` so each of these should be checked but most will likely translate to `crossing:signals=no`.
 - There shouldn’t be any but while I am at it make sure that crossings tagged as `crossing=unmarked` are also tagged with `crossing:markings=no`.

The goal here is that by the end irrespective of whether or not the `crossing=*` deprecation goes though all crossings that are currently mapped within the county will have `crossing:markings=*` and `crossing:signals=*` tagged and likely be mapped to silver tier (all tags for silver tier). If the deprecation goes through we will have finally moved on passed this within Miami Dade. 
