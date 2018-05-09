Casacinema APIs are not working properly, they are wp v2 but there is a problem in the management of parameters as described in [https://github.com/Varying-Vagrant-Vagrants/VVV/issues/1062](https://github.com/Varying-Vagrant-Vagrants/VVV/issues/1062).

The only solution to get the data is to scrape the HTML.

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