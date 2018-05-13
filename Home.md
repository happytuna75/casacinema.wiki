The website [www.casacinema.video](www.casacinema.video) offers a huge collection of movies and series, but has some limitations:
* search is free text and does not allow to search for exampe for the films of a director
* there is a year associated to each film but it is not possible to sort the fils on it 
* there is a IMDb rating associated to each film but it is not possible to sort the fils on it
For these and other reasons we develop a system comprising:
* a data collector written in node.js that fetches the data from [www.casacinema.video](www.casacinema.video) and store them conveniently to allow for search and sorting
* a system of APIs written in node.js that will give convenient access to the fetched data
* a simple website to run searchs and to admin the backend (make it fetch fresh data)
* an iOS app to run searchs and to admin the backend (make it fetch fresh data)
* and Android app to run searchs and to admin the backend (make it fetch fresh data)

The technologies used in this project:
* node.js
* MONGODB
* react.js for the website
* swift for the iOS app
* java for the Android app