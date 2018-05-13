# Introduction

The website [www.casacinema.video](www.casacinema.video) offers a huge collection of movies and series, but has some limitations:
* search is free text and does not allow to search for exampe for the films of a director
* there is a year associated to each film but it is not possible to sort the fils on it 
* there is a IMDb rating associated to each film but it is not possible to sort the fils on it
For these and other reasons we develop a system comprising:
* a data collector written in node.js that fetches the data from [www.casacinema.video](www.casacinema.video) and store them conveniently to allow for search and sorting
* a system of APIs written in node.js that will give convenient access to the fetched data
* a simple website to run searches and to admin the data collector (make it fetch fresh data)
* an iOS app to run searches and to admin the data collector (make it fetch fresh data)
* and Android app to run searches and to admin the data collector (make it fetch fresh data)

# Components

## Data collector
Written in node.js.
* scrapes the pages of [www.casacinema.video](www.casacinema.video) to get the list of categories and the films for each category
* stores the fetched data in a MONGO DB

## APIs
Written in node.js.

Providing the following services:
* fetch list of categories
* fetch list of films for a category
* search and sort films based on
** free text on all fields
** director
** year
* make the Data collector update its data

## Website
Written in react.js.

Providing UI to access the APIs services.

## iOS app
Native iOS app.

Providing UI to access the APIs services.

## Android app
Native Android app.

Providing UI to access the APIs services.

# Technologies
* node.js
* MONGODB
* react.js for the website
* swift for the iOS app
* java for the Android app