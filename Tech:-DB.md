The data could be stored in a traditional SQL DBMS, but their nature suggest to take advantage of a NOSQL DB like MONGODB.

Resources for MONGODB on Mac:
* installation instructions: [https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)
* Official GUI, Compass, choose Community Edition [https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass](https://www.mongodb.com/download-center?jmp=docs&_ga=2.204997206.718059014.1526154298-1114321020.1526154298#compass) 

Here follow a description of the DB in SQL terms and then the description of the MONGODB version.

# SQL DB
## Entities
![](https://www.lucidchart.com/publicSegments/view/bf672b8d-c807-4c5f-ba7f-513c309b26dc/image.jpeg)

**Categories**
```
CREATE TABLE `Category` (
  `slug` VARCHAR(255) NOT NULL PRIMARY KEY,
  `name` TEXT NOT NULL,
  `number_of_movies` SMALLINT NOT NULL DEFAULT 0
);
```

**Films**
```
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
Data in MongoDB has a flexible schema. Collections do not enforce document structure. Decisions that affect how you model data can affect application performance and database capacity.

To model related data, MONGODB offer two alternatives:
* embedded documents
* references

Our scenario will be mainly:
* list the categories
* list the films from a category
Given this scenario, where categories and films are not presented together, with the goal to avoid duplication of data (embedding the category data in each film document) that would be not justified by performance requirements, we decided to adopt a reference based approach.
Here's a reference to the one-to-may pattern: [https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/](https://docs.mongodb.com/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/)

## Collections
**Categories**
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/collection-categories.png?">
Indexes:
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/indexes_categories.png?">

**Films**

NOTE: the category_slug field is a reference to the category collection.
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/collection-films.png?">
Indexes:
<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/indexes_films.png?">
