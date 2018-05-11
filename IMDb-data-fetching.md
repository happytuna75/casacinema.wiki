To get more data than those offered by Casacinema, we rely on IMDb leveraging the fact that the movie page in casacinema has a link to the movie page on IMDb.

IMDb does not provide an API but provides files updated daily as described here: https://www.imdb.com/interfaces/.

The idea is that after fetching a movie from casacinema, we check the related IMDb file for the extra info and if we do not find an entry for that movie we fetch the files again to get the latest version.