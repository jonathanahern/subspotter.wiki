# Technologies and Technical Challenges

"subway-project" is a single page web application built with MERN stack, which incorporates the Google Maps API and AWS S3 hosting service. The back end is built on MongoDB, which will house the user and event data. 

Bundling of client side javascript will be handled by Webpack, and Babel will be used to ensure backwards compatibility. 

### Backend: MongoDB, Express

"subway-project" will have 3 models(users, events, locations)

The back end will handle requests from different users who will either view or create events, which are assigned different locations. 

### Frontend: React, Node.js

The data will be displayed on a map created by the Google Maps API. There will be pins, which will signify where different events took place. Photos of the events will be stored and accessed using AWS. 



## Technical Challenges: 
* Accessing data from MongoDB database and organizing for display
* Incorporating Google Map API to locate subway stops
* BONUS - Permitting camera access to the web browser
* BONUS - implementing React Native to allow for improved mobile performance
* BONUS - search functionality to show different locations

#### [<==Home](https://github.com/jonathanahern/subspotter/wiki)