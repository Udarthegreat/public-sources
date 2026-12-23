---
draft: 1
version: 0.1.0
note: very much WIP at the moment
---

# `Crossing=*` deprecation plan for Miami Dade County Fl:

I created this to document how I plan to perform the [`crossing=*` deprecation](https://wiki.openstreetmap.org/wiki/Proposal:Highway_crossing_cleanup) in Miami Dade County, something I plan to do over the next year (over the course of 2027). 

In the areas I have mapped pedestrian features to silver tier geometry and ensure that alignments are correct as per the latest aerial imagery from the county, Load the same area into JOSM with [Amy Bordenave’s PWG visualizer paint style and tagging preset](https://github.com/lumikeiju/osm-us-pwg) and update tagging of all pedestrian ways to silver tier. While I update tagging to Silver tier remove `crossing=*` from crossings now that the [vote has passed to deprecate](https://wiki.openstreetmap.org/wiki/Proposal:Highway_crossing_cleanup) meany of `crossing=*`'s values. Once I finish my JOSM tagging presets, visualizations and validators for my pass system, I also run those for pass 1 (over the whole area). I will not start removing `crossing=*` in most cases from Miami Dade County until it has landed in the id tagging schema and that lands in iD and that version is on the main OSM website. 

For this work I will use the hashtag `#MDC_crossing_dep` <br>
Over the years there where several types of mistagging as per the current best practice in Miami Dade so I will use this as a chance to fix these as I go, due to this below I have compiled a set of specific tags and how they will be handled as part of this:

 - `crossing_ref=zebra` to `crossing:markings=zebra` as `crossing_ref=zebra` doesn’t really exist in the US and was used (at least by me) before `crossing:markings=*` to represent the same information as `crossing:markings=zebra` so should be a clean conversion. Though markings may have changed since it was initially set so spot check if the markings have changed. 
 - `crossing=traffic_signals` to `crossing:signals=yes` (though spot check if things haven’t changed since) as (especially within the area I have also done to silver tier geometry at this point) `crossing=traffic_signals` has been used to mean the same things as `crossing:signals=yes`. It will not be as clear on areas outside of the silver tier area as mapping of this is inconsistent outside of this area. Also for mid-block crossings check if a crossing is controlled by traffic signals or a RRFB.
 - `crossing=uncontrolled`, this one is less straight forward, in the past I was not necessarily looking if a crossings that was already mapped was stop signs or traffic lights so there are probably some crossings currently tagged as `crossing=uncontrolled` that are actually `crossing:signals=yes` so each of these should be spot checked but most will likely translate to `crossing:signals=no`.
 - There shouldn’t be any but while I am at it make sure that crossings tagged as `crossing=unmarked` are also tagged with `crossing:markings=no`.
 - Make sure to also look at `highway=cycleway` + `cycleway=crossing` + `bicycle=designated` + `foot=designated` aka cycle and foot crossings are also done as part of these conversions, so make sure they have `crossing:markings=*`, `crossing:signals=*` and no `crossing=*`
 - There are some ways currently tagged as `highway=crossing` that should really be tagged as `highway=footway` + `footway=link` check for these and tag them correctly as before I learned about `footway=link` I tagged these as unmarked crossings so there are quite a few of these remaining. 

The goal here is that by the end all crossings that are currently mapped within the county will have `crossing:markings=*` and `crossing:signals=*` tagged and likely be mapped to silver tier (all tags for silver tier) and very few if any `crossing=*` will exist within the county. Since the deprecation passed we will have finally moved on passed this within Miami Dade. 
