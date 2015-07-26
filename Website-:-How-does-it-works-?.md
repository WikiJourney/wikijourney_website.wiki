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

### Find POI and WikiVoyage guides around

This is simple : the website contacts WikiJourney API. The input is typically GPS coordinates, the range and the number maximum of POI. It also send the current language of the Website, to only have datas corresponding to the user's language.
Once the JSON is decoded and error are checked, it's sent to the JS script.

### Display the map
The map is displayed with MapBox. It's an OpenSource project which allows the integration of OSM map in a website in a very easy way.
A marker is created for every POI we can find in the list. There's also a marker for the user's position.
A click on a marker opens a Pop-up window which propose to add the POI in the cart.

### Cart
The cart is basically a JS array, and its display is refreshed every time an operation is made on it.
* Adding a POI to the cart
* Reorganize POI : there are some algorithms to switch elements from the cart array. 
* Deleting a POI : basically slicing the Array
* Clear POI lists

### Exporting POI list
26-07-2015 : When the "Export" button is clicked, the array is sent in the json format to another page. For the moment, it does absolutely nothing, but it's ready.

### WikiVoyage integration
If there are WikiVoyage guides in the WikiJourney API return, we display it. It's as simple as that.

# Translation system
## Languages Files
All text of the website is stored in php files, which are included on the loading of the page. For instance, if the user's language is french, then the file charged is fr.php. 
All languages files have the same structure, with same defines, who are linked to text on the html pages. So, it's easy to translate the site in an other language : just make a copy of en.php for instance, replace all english content with your language, change its name, and commit it.

_Note : Sometimes, we add some functions. So we add more reference in the language file. If for example developers can't speak russian or italian, they will write in english. Please come back often to see if the language file you created contains new references._

_Note 2 : For the moment, developer team is only composed of French people. English is not our native language, but we are trying to write all the documentation and comments in english in order to be understood by the community. If you speak english better than us (and I'm sure you do), you can improve and correct the english translation. Thank you very much !_

## Switching between languages
The code for this is in include/haut.php. It's full secured, that's mean he's waiting for some languages only. Once you created a new language page, please add it on haut.php page. Add it also on action.php. Thanks !
The user's language is stored in a cookie on his computer. That's the only cookie WikiJourney currently use.