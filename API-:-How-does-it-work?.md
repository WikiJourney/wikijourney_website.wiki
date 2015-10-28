Last update : 28/10/2015<br/>
Version : Beta 1.0

# Introduction

WikiJourney is based on two systems: a website, and a mobile application. Both use data from Wikidata and WikiVoyage, not exactly in the same way, but they are making the same requests to those websites. That's why we took the decision to separate the part that's making requests to Wikidata's and Wikivoyage's API, and to put it in our own API.

So, the application and the website send requests to a unique API, which contacts Wikidata and WikiVoyage, find informations, check errors, and make a beautiful JSON object which can be sent back.

Our API is used by our mobile application and our website, but can also be used by anyone who wants to create a solution like us. For the moment (28/10/2015), no token is needed to access the API, but maybe in a future version.


#How does it work?
## First: decode GET query and get coordinates

As the API works by URL which can contains the parameters, we first have to decode this URL. The user's input is secured.
If the user has made a request which contains coordinates (longitude / latitude), we can directly call Wikimedia's API. If the user sent the name of a place instead, we need to find coordinates. To do so, we use the [OpenStreetMaps nominatim system](http://nominatim.openstreetmap.org/).

## Contacting WikiVoyage API
We make the request to the API, using file_get_contents, then we decode the JSON answer. If there are WikiVoyage guides around user's position, we put it in an array. Then we prepare the output, which will contain, for each guide:
* Title (depend of the language used)
* Site link (depend of the language used)
* Coordinates (if we want to put it on a map or whatever)
* Link to thumbnail (if the option is enabled)

## Contacting WikiData API
First, we use the API from wmflabs to find POI around, using file_get_contents. Then we make several requests in the same time, using cURL. It allows us to make several calls in the same time, making the API faster. In the output, we have, for each POI: 
* ID of the Point Of Interest
* Title of the POI
* Coordinates
* Link to Wikipedia's page
* Link to page's thumbnail
* Type name and id (for example for a cemetery it will return "cemetery" and "39614"). It's very useful to put different markers when we display the map.
So we have an array containing those information for each POI.
For more details, please refer to the source code.

## Error management
For each step, each network call, there is an error detection. If their is an error, the value of err_check.value in the JSON return will be true, and the reason of the error could be found in err_check.err_msg.