# Update OSM Data

* `cd /var/www/vhosts/provelobern-geomapfish/private/provelobern_bicyclerouteplanner/routing`
* Do steps 2-7 in
https://github.com/camptocamp/provelobern_bicyclerouteplanner/blob/master/routing/README

# Update Profile

* Change profile in https://github.com/camptocamp/provelobern_bicyclerouteplanner/tree/master/routing/profiles
* Put the code on the server: [[Git How To]]
* Do steps 5-7 in
https://github.com/camptocamp/provelobern_bicyclerouteplanner/blob/master/routing/README

## Updating a Profile with a smaller BBOX

* do step 2-3
* Extract the OSM File from the compressed PBF file, name it switzerland-padded.osm : `osmosis --read-pbf file="switzerland-padded.osm.pbf" --write-xml file="switzerland-padded.osm" `
* Create a new subfolder `mdir swiss`
* Move the .osm and the .osm.pbf into the subfolder: `mv switzerland-padded.osm.pbf swiss/switzerland-padded.osm.pbf` and `mv switzerland-padded.osm swiss/switzerland-padded.osm`
* Create a new file with clipped data around a BBOX, f.e. Bern area : `osmosis  --read-xml enableDateParsing=no file=swiss/switzerland-padded.osm  --bounding-box top=47 left=7.2 bottom=46.9 right=7.6 --write-xml file=swiss_extract.osm`
* Continue with steps 4-6
 * if you want, you can re-generate only one profile, by doing f.e. `../generate_new_network.sh PROFILE=fast` at step 6
