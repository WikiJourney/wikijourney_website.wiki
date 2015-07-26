# Introduction

If you want to contribute to our project, maybe you want some informations on how the system works. Normally, the files are well structured and well commented. If you find some files which are not, please contact us !

# The map system

## Index.php

This is the first page the user arrives on. He can look for Point Of Interests (POI) around his own position or around a certain place. The user is located thanks to the navigator.geolocation properties (but we're still experiencing trouble with Firefox using this method). Datas from the form and GPS coordinates of the user are sent to map.php using POST datas.

## Map.php

The heart of our system ! :wink: 

### Getting the GPS coordinates

If the user used geolocation around him, coordinates are in the POST datas. Of course, we check it to verify the navigator supports geolocation and to be sure we can go further in the code. If not, the user is redirected to index.php.
If the user chose to find POI around a special destination, we extracts GPS coordinates of this location thanks to OpenStreetMaps nominatim system. Please refer to the source code for further information.

-- To be continued --