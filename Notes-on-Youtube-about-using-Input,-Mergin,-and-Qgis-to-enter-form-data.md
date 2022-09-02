Great Youtube of how to do this based on survey in S. Africa
[https://www.youtube.com/watch?v=lxgUY7zcH1Q](https://www.youtube.com/watch?v=lxgUY7zcH1Q)

Notes:

* separate context layers from data entry layers into separate geopackages
  * context layers 
    * don't change and don't have to be synced repeatedly
    * can contain old data, polygons, destination points, trails, etc.
  * data entry layers
    * Point layer for input form
    * lookup tables for form
    * these need to be synced often
* mbtiles layers 
  * contain background imagery
  * to be stored on device and not synced for offline use in bad cell locations
* Large projects can produce tons of data you don't want everyone syncing
* Lookup tables allow you to store input values but not long versions of names or all of the possible inputs to avoid higher sync overhead
* need to train to make sure device has captured GPS before recording a point
* Another app that uses image/button-based data entry might work better for biodiversity surveys

