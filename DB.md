# Base entities: categories and films
![](https://www.lucidchart.com/publicSegments/view/75533729-b8e7-4723-a2c1-678885c37d06/image.png )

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
