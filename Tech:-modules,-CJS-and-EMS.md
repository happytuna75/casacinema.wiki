For the purpose of experimenting, we will adopt ES Modules, available in node.js through an experimental feature (`--experimental-modules`).

Since some external librarie (eg Cheerio and Request) are CommonJS Modules, we will mix the two approaches.

This it the structure of the modules.

| CJS Modules | ES Modules |
| --- | --- |
| Cheerio | CasaCinemaScraper |
| Request | MongoDBClient |