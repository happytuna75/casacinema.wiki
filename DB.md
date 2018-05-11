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
  `year` <type> SMALLINT NOT NULL,
  `lenght` <type> SMALLINT NOT NULL,
  `director` <type> VARCHAR(255),
  `country` <type>,  `link` TEXT NOT NULL,
  `thumbnail` TEXT NOT NULL,
  `imdb_id` VARCHAR(255),
  `imdb_rating` DECIMAL(3,1),
  `category` VARCHAR(255),
  FOREIGN KEY (category) REFERENCES Category(slug)
);
```
