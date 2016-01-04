# Update OSM Data

* `cd /var/www/vhosts/provelobern-geomapfish/private/provelobern_bicyclerouteplanner/routing`
* Do steps 2-7 in
https://github.com/camptocamp/provelobern_bicyclerouteplanner/blob/master/routing/README

# Update Profile

## Update Profile without updating OSM data

* Change profile in https://github.com/camptocamp/provelobern_bicyclerouteplanner/tree/master/routing/profiles
* Put the code on the server: [[Git How To]]

Now you have 2 options:

A) wait for the next day (automatic network generation each morning at 6am)

B) recalculate the network manually:

* make sure you are using bash as the sigdev user: `sudo -u sigdev bash -l`
* go to the folder by doing `cd /var/www/vhosts/provelobern-geomapfish/private/provelobern_bicyclerouteplanner/routing/<a date value>/`
* copy and overwrite the profile files: `cp ../profiles/fast.lua ../profiles/quiet.lua ../profiles/ebike.lua profiles/`
* Do steps 5-7 in
https://github.com/camptocamp/provelobern_bicyclerouteplanner/blob/master/routing/README

## Updating a Profile with a smaller BBOX

* make sure you are using bash as the sigdev user: `sudo -u sigdev bash -l`
* do step 2-3 (Download data, go to directory)
* Extract the OSM File from the compressed PBF file, name it switzerland-padded.osm:
 * `osmosis --read-pbf file="switzerland-padded.osm.pbf" --write-xml file="switzerland-padded.osm" `
* Create a new subfolder
 * `mkdir swiss`
* Move the .osm and the .osm.pbf into the subfolder:
 * `mv switzerland-padded.osm.pbf swiss/switzerland-padded.osm.pbf`
 * `mv switzerland-padded.osm swiss/switzerland-padded.osm`
* Create a new file with clipped data around a BBOX, f.e. Bern area (about 5 min network generation time) : 
 * `osmosis  --read-xml enableDateParsing=no file=swiss/switzerland-padded.osm  --bounding-box top=47 left=7.2 bottom=46.9 right=7.6 --write-pbf file=switzerland-padded.osm.pbf`
* Continue with steps 4-6 (Importing OSM data, stop networks, Generating OSRM networks)
 * you can also just generate one profile, by doing f.e. only the fast one `../generate_new_network.sh fast` at step 6.

