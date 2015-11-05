Last update : 05/11/2015<br/>
Version : Beta 1.1

# Introduction

WikiJourney is based on two systems: a website and a mobile application. Both use data from Wikidata and WikiVoyage; and though they do not do it exactly the same way, they are making the same requests to those websites. That's why we took the decision to separate the part of our code that's making requests to Wikidata's and Wikivoyage's API, to create our own API.

The application and the website thus send requests to a unique API, which contacts Wikidata and WikiVoyage, finds informations, checks errors, and wraps those information a nice JSON object which can be sent back.

Our API is used by our mobile application and our website, but can also be used by anyone who needs those information for a project. No token is currently (28/10/2015) needed to access the API, though we may change that in a future version.


#How does it work?
## First: decode GET query and get coordinates

Since the API parameters are sent out through URL, we first have to decode it. The user's input is secured.
If the user has made a request which contains coordinates (longitude / latitude), we can call Wikimedia's API directly. If the user sent the name of a place instead, we need to find coordinates. To do so, we use the [OpenStreetMaps nominatim system](http://nominatim.openstreetmap.org/).

## Contacting WikiVoyage API
We make a request to the API, using file_get_contents(). We then decode the JSON answer. If there are WikiVoyage guides around user's position, they are put in an array. Next, we create the output, which will contain, for each guide:
* Title (depends on the chosen language)
* Site link (depends on the chosen language)
* Coordinates (if we want to put it on a map or something)
* Link to thumbnail (if the option is enabled)

## Contacting WikiData API
First off, we use the API from wmflabs to find POI around the user, using the file_get_contents function. We then make several simultaneous requests, using cURL. It allows us to make several calls at the same time, thus creating a faster API. In the output, we have, for each POI: 
* ID of the Point Of Interest
* Title of the POI
* Coordinates
* Link to Wikipedia's page
* Link to page's thumbnail
* Type name and id (for example, a cemetery will return "cemetery" and "39614"). Those are very useful to create and display markers on the map.

In the end, we have an array containing those information for each POI.

Since the Beta 1.1, a database stocking informations on POI has been implemented. Now, each time a POI is downloaded from Wikidata, it is noted in the database. The next time, information about this POI are directly collected from the database, making the system faster for places which are frequently visited. This work the same as a cache system, and POI are deleted every two weeks by a crontab in order to keep fresh informations.

For people who wants to clone the code : the database is not necessary. If no database has been set up for caching POI's informations, the system will work the same usually, making requests to Wikidata without displaying any errors. It's just going to be a little slower.

For more details, please refer to the source code.

## Error management
For each step, each network call, there is an error detection. If an error occurs, the value of err_check.value in the JSON return will be 'true'; the reason for that error can be found in err_check.err_msg.