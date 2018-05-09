# Categories scraping
The address of the home page is: [https://www.casacinema.video/](https://www.casacinema.video/).
In the home page we look for the following structure
```
<div class="container home-cats">
	<h2>Categorie</h2>
		<ul>
                <li><a href="/prime-visioni/">PRIME VISIONI</a></li>
                <li><a href="/genere/film/">ULTIMI FILM</a></li>
                <li><a href="/genere/serie-tv/">ULTIME SERIE TV</a></li>

		<li><a href="/genere/film/animazione/">Animazione</a></li>
		<li><a href="/genere/film/anime/">Anime</a></li>
		<li><a href="/genere/film/avventura/">Avventura</a></li>
		<li><a href="/genere/film/azione/">Azione</a></li>
		<li><a href="/genere/film/biografico/">Biografico</a></li>
		<li><a href="/genere/film/cartoni/">Cartoni</a></li>
		<li><a href="/genere/film/comico/">Comico</a></li>
		<li><a href="/genere/film/commedia/">Commedia</a></li>
		<li><a href="/genere/film/documentario/">Documentario</a></li>
		<li><a href="/genere/film/drammatico/">Drammatico</a></li>
		<li><a href="/genere/film/erotico/">Erotico</a></li>
		<li><a href="/genere/film/fantascienza/">Fantascienza</a></li>
		<li><a href="/genere/film/fantasy/">Fantasy</a></li>
		<li><a href="/genere/film/giallo/">Giallo</a></li>
		<li><a href="/genere/film/guerra/">Guerra</a></li>
		<li><a href="/genere/film/horror/">Horror</a></li>
		<li><a href="/genere/film/musical/">Musical</a></li>
		<li><a href="/genere/film/poliziesco/">Poliziesco</a></li>
		<li><a href="/genere/film/romantico/">Romantico</a></li>
		<li><a href="/genere/film/storico/">Storico</a></li>
		<li><a href="/genere/film/thriller/">Thriller</a></li>
		<li><a href="/genere/film/western/">Western</a></li>
	</ul>
	<div class="clear"></div>
</div>
```
that defines 3 different types of link to categories:

* ```<li><a href="/prime-visioni/">PRIME VISIONI</a></li>``` --> category `prime-visioni`

* ```<li><a href="/genere/film/">ULTIMI FILM</a></li>``` --> we ignore this since it is a link to a flat list of movies

* ```<li><a href="/genere/serie-tv/">ULTIME SERIE TV</a></li>``` --> category `serie-tv`

* ```<li><a href="/genere/film/XXX/">Animazione</a></li>``` --> category `XXX`

Ad ogni categoria viene associato uno `slug` e un `name`:
* `slug`: il valore dell'href nel link
* `name`: la stringa che è compresa fra gli ultimi due / nello `slug` alla quale sono stati rimossi eventuali -
Il link alla pagina di una categoria è dato da `https://www.casacinema.video` concatenato con lo `slug` (verificando che fra i due ci sia un / e che il link finisca con un /).

# Movies scraping
## Single movie
Once a category page is loaded, we look the following structure
```
<li>
	<a href="https://www.casacinema.video/avengers-infinity-war.html" data-thumbnail="https://www.casacinema.video/wp-content/uploads/2018/05/Avengers-Infinity-War.jpg">
		<div>
                	<div class="title">Avengers: Infinity War</div>
                	<div class="episode" title="IMDb">9.0</div>
		</div>
		<a href="https://www.casacinema.video/fdh/wth.php?u=YXZlbmdlcnMtaW5maW5pdHktd2Fy" target="__blank">
			<p>
				<i class="fa fa-play-circle-o" aria-hidden="true"></i>
				Guarda ora
			</p>
		</a>
	</a>
</li>
```
that defines a link to a movie and is rendered as follows

<img src="https://github.com/happytuna75/casacinema/blob/master/docs/wiki%20images/film.png" width="200">

The parts that are of interest for us are the following
```
<a href="https://www.casacinema.video/avengers-infinity-war.html" data-thumbnail="https://www.casacinema.video/wp-content/uploads/2018/05/Avengers-Infinity-War.jpg">
	<div>
                <div class="title">Avengers: Infinity War</div>
                <div class="episode" title="IMDb">9.0</div>
	</div>
```
that define

* `<a href="https://www.casacinema.video/avengers-infinity-war.html" data-thumbnail="https://www.casacinema.video/wp-content/uploads/2018/05/Avengers-Infinity-War.jpg">` the link to the film page and the thumbnail
* `<div class="title">Avengers: Infinity War</div>` the title
* `<div class="episode" title="IMDb">9.0</div>` the rating on IMDB

so in this case we would have the following data
```
title: Avengers: Infinity War
thumbnail: https://www.casacinema.video/wp-content/uploads/2018/05/Avengers-Infinity-War.jpg
link: https://www.casacinema.video/avengers-infinity-war.html
IMBb rating: 9.0
```
## Pagination
Categories pages can be paginated, so when scraping such a page we look for the following structure
```
<div class="navigation">
	<ul>
		<li class="active"><a href="https://www.casacinema.video/genere/film/azione">1</a></li>
		<li><a href="https://www.casacinema.video/genere/film/azione/page/2">2</a></li>
		<li><a href="https://www.casacinema.video/genere/film/azione/page/3">3</a></li>
		<li> … </li>
		<li><a href="https://www.casacinema.video/genere/film/azione/page/158">158</a></li>
		<li><a href="https://www.casacinema.video/genere/film/azione/page/2" >Pagina successiva &raquo;</a></li>
	</ul>
</div>
```
thad defines the list of links to the current and following pages
* `<li class="active"><a href="XXX">N</a></li>` link to the current page, the link does NOT contain `/page/N`
* `<li><a href="https://www.casacinema.video/genere/film/azione/page/N">N</a></li>` link to another page

To fetch all the film pages of the current category, after loading the first page from the link to the category, we check the navigation structure looking for the first link that does not have the `class="active"` and come after the link that has `class="active"`, if we find it we load the related page, if not it means that the current one is the last page of the category.
