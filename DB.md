# Base entities: categories and films
![](https://www.lucidchart.com/publicSegments/view/8d52f2a9-f310-4e5b-a141-e82201d7b220/image.jpeg)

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
