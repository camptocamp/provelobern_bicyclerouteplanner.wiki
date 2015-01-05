# Routing profiles

Generally:
* find details on tags and values here: http://taginfo.osm.ch/
* The highway tag is the primary tag used for any kind of street or way. (not the same as "Autobahn", which is http://taginfo.osm.ch/tags/highway=motorway#map)
* all [units are km/h](https://github.com/Project-OSRM/osrm-backend/issues/1176#issuecomment-54609766)
* [[Routing Profile Discussion]]


## Tags and Criteria

### included

(speed variables: default_speed = 15 and walking_speed = 6 )

key: cycleway (speed: 15), including:
* track, lane
* opposite
* opposite_lane
* opposite_track
* share_busway
* sharrow
* shared

key: highway, including:
  * ["cycleway"] = default_speed,
  * ["primary"] = default_speed,
  * ["primary_link"] = default_speed,
  * ["secondary"] = default_speed,
  * ["secondary_link"] = default_speed,
  * ["tertiary"] = default_speed,
  * ["tertiary_link"] = default_speed,
  * ["residential"] = default_speed,
  * ["unclassified"] = default_speed,
  * ["living_street"] = default_speed,
  * ["road"] = default_speed,
  * ["service"] = default_speed,
  * ["track"] = 12,
  * ["path"] = 12
  * ["footway"] = walking_speed,
  * ["pedestrian"] = walking_speed,
  * ["steps"] = 2

key railway: (bst: ist dies für relevant?)
 * ["platform"] = walking_speed

key amenity: (bst: ist dies für relevant?)
 * ["parking"] = 10,
 * ["parking_entrance"] = 10

key man_made: (bst: ist dies relevant?)
 * ["pier"] = walking_speed

key route:
 * ["ferry"] = 5

key surfaces (if a highway has this surface, the speed is set by the surface):
  * ["asphalt"] = default_speed,
  * ["cobblestone:flattened"] = 10,
  * ["paving_stones"] = 10,
  * ["compacted"] = 10,
  * ["cobblestone"] = 6,
  * ["unpaved"] = 6,
  * ["fine_gravel"] = 6,
  * ["gravel"] = 6,
  * ["fine_gravel"] = 6,
  * ["pebbelstone"] = 6,
  * ["ground"] = 6,
  * ["dirt"] = 6,
  * ["earth"] = 6,
  * ["grass"] = 6,
  * ["mud"] = 3,
  * ["sand"] = 3


#### other rules:

height data:
 * speed = [speed] *...some forumla...* [height difference in m]

surface speed:
 * https://github.com/sosm/cbf-routing-profiles/blob/master/bike-city.lua#L113-L125 and https://github.com/sosm/cbf-routing-profiles/blob/master/bike-city.lua#L154
   * with adjust_speed_by_surface(source, surfaces, default) in https://github.com/sosm/cbf-routing-profiles/blob/master/lib/highway.lua#L56-L68
 
passes a barrier if:
* barrier:cycle_barrier
* barrier:bollard
* barrier:entrance
* barrier:cattle_grid
* barrier:border_control
* barrier:toll_booth
* barrier:sally_port
* barrier:gate
* barrier:no
http://taginfo.osm.ch/keys/barrier#values

OSRM parameters (will be used in the code):
 * traffic_signal_penalty  = 5  -- seconds (average delay seconds)
 * u_turn_penalty      = 20  --  seconds ? (delay seconds)
 * use_turn_restrictions   = false -- using OSM turn restriction tags or not
 * turn_penalty      = 60  -- value to add for turning, will be used [to calculate turn penalties](https://github.com/Project-OSRM/osrm-backend/issues/860) together  with the turning angle
 * turn_bias         = 1.4  -- turning left has a higher penalty than turning right (value 1 would be equal)

### excluded

* any way that has none of the above key/values (f.e. railways, highway:motorways)

* ways that have the following key/values are excluded:
 * access:no
 * access:private
 * access:agricultural
 * access:forestery

### one way tags

the following tags / values are respected:

* oneway:bicycle=no [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L194) and [here](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L304)

* cycleway=opposite https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L310
* cycleway=opposite_lane is also found by the [string.find function](http://lua-users.org/wiki/StringLibraryTutorial) above 

* bicycle=yes (by the [access tag whitelist](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L6))
* bicycle=designated (by the [access tag whitelist](https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua#L6))

not treated:
* bicycle:backward=yes -> used 4 times in whole Switzerland. Integration will be costly for very few output. Use (and instruct your users) to tag rather oneway:bicycle=no


### source
entire logic: https://github.com/Project-OSRM/osrm-backend/blob/master/profiles/bicycle.lua (but here with railways)

alternative (simpler): https://github.com/sosm/cbf-routing-profiles/blob/master/bike-city.lua

# diverse / wish / to discuss

* use weight instead of speed -> https://github.com/Project-OSRM/osrm-backend/issues/77
* use relations (for SchweizMobil routes) -> https://github.com/Project-OSRM/osrm-backend/issues/482
* integrate bicycle:backward=yes (but it is only used 4 times in Switzerland)
* Tags mit highway:give_way gleich wie Traffic Light Penalties behandelt.
* https://wiki.openstreetmap.org/wiki/DE%3AKey%3Apsv to avoid narrow cycle place next to tram
* 3D heights in OSM
