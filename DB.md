The data could be stored in a traditional SQL DBMS, but their nature suggest to take advantage of a NOSQL DB like MONGODB.

Resources for MONGODB on Mac:
* installation instructions: [https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)
* Official GUI, Compass, choose Community Edition [https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass](https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass) 

Here follow a description of the DB in SQL terms and then the description of the MONGODB version.

# SQL DB
## Base entities: categories and films
![](https://www.lucidchart.com/publicSegments/view/ecaadade-31c1-4e83-a394-90643a5b2a9b/image.jpeg)

```
CREATE TABLE `Category` (
  `slug` VARCHAR(255) NOT NULL PRIMARY KEY,
  `name` TEXT NOT NULL,
  `number_of_movies` SMALLINT NOT NULL DEFAULT 0
);

CREATE TABLE `Film` (
    `title` VARCHAR(255) NOT NULL PRIMARY KEY,
    `year` SMALLINT NOT NULL DEFAULT 0,
    `lenght` SMALLINT NOT NULL DEFAULT 0,
    `director` VARCHAR(255) NOT NULL DEFAULT 'unkown',
    `country` VARCHAR(255) NOT NULL DEFAULT 'unkown',
    `link` VARCHAR(255) NOT NULL,
    `thumbnail` VARCHAR(255),
    `imdb_id` VARCHAR(255) NOT NULL DEFAULT 'unkown',
    `imdb_rating` DECIMAL(3 , 1) NOT NULL DEFAULT 0,
    `category` VARCHAR(255) NOT NULL ,
    FOREIGN KEY (category)
        REFERENCES Category (slug)
);
```

# MONGODB
## Base collections: categories and films
**Categories**
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/collection-categories.png?">

**Films**
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/collection-films.png?">

