# Base entities: categories and films
![](https://www.lucidchart.com/publicSegments/view/8d52f2a9-f310-4e5b-a141-e82201d7b220/image.jpeg)

```
CREATE TABLE `Category` (
  `slug` VARCHAR(255) NOT NULL PRIMARY KEY,
  `name` TEXT NOT NULL
);

CREATE TABLE `Film` (
  `title` VARCHAR(255) NOT NULL PRIMARY KEY,
  `link` TEXT NOT NULL,
  `thumbnail` TEXT NOT NULL,
  `imdb_rating` DECIMAL(3,1),
  `category` VARCHAR(255),
  FOREIGN KEY (category) REFERENCES Category(slug)
);
```
