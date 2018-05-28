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

# Tech stack
The main tech stack is MERN

<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/mern.png?">

**Tools and technologies**

* **javascript**
  * Promises: [https://developers.google.com/web/fundamentals/primers/promises#whats-all-the-fuss-about](https://developers.google.com/web/fundamentals/primers/promises#whats-all-the-fuss-about)
  * async and wait: https://medium.com/@_bengarrison/javascript-es8-introducing-async-await-functions-7a471ec7de8a
* **node.js**
  * Official documentation: [https://nodejs.org/it/](https://nodejs.org/it/)
  * Promises in node.j: [https://medium.com/dev-bits/writing-neat-asynchronous-node-js-code-with-promises-32ed3a4fd098](https://medium.com/dev-bits/writing-neat-asynchronous-node-js-code-with-promises-32ed3a4fd098)
* **Cheerio (for scraping)**
  * GITHUB: [https://github.com/cheeriojs/cheerio](https://github.com/cheeriojs/cheerio)
  * Cheerio and node.js: https://www.digitalocean.com/community/tutorials/how-to-use-node-js-request-and-cheerio-to-set-up-simple-web-scraping](https://www.digitalocean.com/community/tutorials/how-to-use-node-js-request-and-cheerio-to-set-up-simple-web-scraping)
  * Interesting article on scraping and node.js: [https://medium.com/@designman/building-a-performant-web-scraper-in-node-js-5f4449674163](https://medium.com/@designman/building-a-performant-web-scraper-in-node-js-5f4449674163)
* **Express.js (for the APIs framework)**: [http://expressjs.com/](http://expressjs.com/)
* **MONGODB**
  * Official documentation: [https://docs.mongodb.com/manual/core/document/](https://docs.mongodb.com/manual/core/document/)
  * Mac installation instructions: [https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)
  * Official GUI, Compass, choose Community Edition [https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass](https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass) 
  * MONGODB and node.js: [https://www.mongodb.com/blog/post/the-modern-application-stack-part-1-introducing-the-mean-stack](https://www.mongodb.com/blog/post/the-modern-application-stack-part-1-introducing-the-mean-stack), [https://www.mongodb.com/blog/post/the-modern-application-stack-part-2-using-mongodb-with-nodejs](https://www.mongodb.com/blog/post/the-modern-application-stack-part-2-using-mongodb-with-nodejs)
  * MONGODB driver for node.js: [http://mongodb.github.io/node-mongodb-native/2.0/api/index.html](http://mongodb.github.io/node-mongodb-native/2.0/api/index.html)
  * Thinking in documents: [https://www.mongodb.com/blog/post/thinking-documents-part-1?jmp=docs&_ga=2.245957314.718059014.1526154298-1114321020.1526154298](https://www.mongodb.com/blog/post/thinking-documents-part-1?jmp=docs&_ga=2.245957314.718059014.1526154298-1114321020.1526154298)
  * References and one-to-may pattern: [https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/](https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/)
* **react.js (for the website)**
* **swift (for the iOS app)**
* **java (for the Android app)**