<p>En quoi consistent précisément les données numériques&nbsp;?

Voici un exemple lié à
l’histoire de Corse afin d’illustrer concrètement le nouveau
contexte de la recherche<a class="sdfootnoteanc" name="sdfootnote1anc" href="#sdfootnote1sym"><sup>1</sup></a>.
Le site web <i>OpenDataCorsica </i>publie une «&nbsp;Liste des
monuments historiques de Corse&nbsp;»<a class="sdfootnoteanc" name="sdfootnote2anc" href="#sdfootnote2sym"><sup>2</sup></a>.
Celle-ci regroupe plus de trois cent monuments avec quelques éléments
d’identification assortis de leur géolocalisation, ce qui permet
de les placer automatiquement sur une carte. Si on télécharge cette
liste et produit une distribution des monuments par type on constate
que les monuments le plus fréquents sont de type «&nbsp;architecture
religieuse&nbsp;» (164), suivi par architecture militaire (49),
domestique (36) puis site archéologique (26). Ces données sont
issues de la base «&nbsp;Patrimoine architectural (Mérimée)&nbsp;»
du Ministère de la Culture qui fournit des renseignements
supplémentaires avec des photos de chaque monument, par exemple le
site «&nbsp;Alignement de menhirs de Pagliajo&nbsp;»<a class="sdfootnoteanc" name="sdfootnote3anc" href="#sdfootnote3sym"><sup>3</sup></a>.
En utilisant l’identifiant Mérimée (PA00099118) on peut exécuter
une requête SPARQL<a class="sdfootnoteanc" name="sdfootnote4anc" href="#sdfootnote4sym"><sup>4</sup></a>
sur la plateforme Wikidata<a class="sdfootnoteanc" name="sdfootnote5anc" href="#sdfootnote5sym"><sup>5</sup></a>
et retrouver l’identifiant VIAF du site du Pagliajo ou Palaghju
(Sartène), de là rebondir sur la page Wikipedia du site
mégalithique<a class="sdfootnoteanc" name="sdfootnote6anc" href="#sdfootnote6sym"><sup>6</sup></a>,
qui contient des images et informations supplémentaires sous forme
de textes, ou sur la version sous forme de données DBPedia<a class="sdfootnoteanc" name="sdfootnote7anc" href="#sdfootnote7sym"><sup>7</sup></a>
qui relie ce site à d’autres pages web et ressources. On peut
rebondir depuis DBPedia vers la notice de Roger Grosjean
(1920-1975)<a class="sdfootnoteanc" name="sdfootnote8anc" href="#sdfootnote8sym"><sup>8</sup></a>,
archéologue et directeur du Centre de préhistoire corse (1964)<a class="sdfootnoteanc" name="sdfootnote9anc" href="#sdfootnote9sym"><sup>9</sup></a>,
et, par l’intermédiaire du fichier d’autorités IdRef<a class="sdfootnoteanc" name="sdfootnote10anc" href="#sdfootnote10sym"><sup>10</sup></a>,
atterrir sur la version numérique de son article «&nbsp;Les
alignements de Pagliaiu (Sartène, Corse)&nbsp;» publiée sur la
plateforme Persée (Grosjean 1972). 
</p>
<div id="sdfootnote1"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote1sym" href="#sdfootnote1anc">1</a>Ce<font size="2" style="font-size: 10pt">t
	article est issu d’une </font>communication aux Premières
	journées historiographiques corses en juillet 2021.</p>
</div>
<div id="sdfootnote2"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote2sym" href="#sdfootnote2anc">2</a><a class="western" href="https://data.corse.fr/explore/dataset/liste-des-monuments-historiques-en-corse/table/">https://data.corse.fr/explore/dataset/liste-des-monuments-historiques-en-corse/table</a></p>
</div>
<div id="sdfootnote3"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote3sym" href="#sdfootnote3anc">3</a><a class="western" href="https://www.pop.culture.gouv.fr/notice/merimee/PA00099118">https://www.pop.culture.gouv.fr/notice/merimee/PA00099118</a></p>
</div>
<div id="sdfootnote4"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote4sym" href="#sdfootnote4anc">4</a><a class="western" href="https://fr.wikipedia.org/wiki/SPARQL">https://fr.wikipedia.org/wiki/SPARQL</a></p>
</div>
<div id="sdfootnote5"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote5sym" href="#sdfootnote5anc">5</a><a class="western" href="https://query.wikidata.org/">https://query.wikidata.org</a>
	(<a class="western" href="https://query.wikidata.org/#PREFIX%20schema%3A%20%3Chttp%3A%2F%2Fschema.org%2F%3E%0APREFIX%20wikibase%3A%20%3Chttp%3A%2F%2Fwikiba.se%2Fontology%23%3E%0APREFIX%20wdt%3A%20%3Chttp%3A%2F%2Fwww.wikidata.org%2Fprop%2Fdirect%2F%3E%0APREFIX%20rdf%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0ASELECT%20%3Fsub%20%3Fp%20%20%3Fo%20%7B%0A%20%20%3Fsub%20%3Fp%20%3Fo.%0AFILTER%20%28%20%27p%3A%27%20NOT%20IN%20%28%3Fp%29%20%29%0A%20%20%0A%20%20%7B%0A%20%20%3Fsub%20wdt%3AP380%20%3Fobj%20.%20%20%23%20wdt%3AP380%20%3D%20M%C3%A9rim%C3%A9e%20ID%0A%20%20FILTER%20%28%3Fobj%20IN%20%28%27PA2A000019%27%2C%27PA2A000018%27%2C%27PA2A000002%27%2C%27PA2A000001%27%2C%27PA2A000017%27%2C%27PA00099103%27%2C%27PA00099147%27%2C%27PA00099098%27%2C%27PA00132603%27%2C%27PA00099104%27%2C%27PA00099065%27%2C%27PA00099084%27%2C%27PA2A000012%27%2C%27PA00099093%27%2C%27PA00099111%27%2C%27PA00099083%27%2C%27PA00099059%27%2C%27PA00099142%27%2C%27PA00099141%27%2C%27PA00099105%27%2C%27PA00099067%27%2C%27PA00099116%27%2C%27PA00099063%27%2C%27PA00099058%27%2C%27PA00125387%27%2C%27PA00099078%27%2C%27PA00099064%27%2C%27PA2A000016%27%2C%27PA00099118%27%2C%27PA00099225%27%2C%27PA00099156%27%2C%27PA00099266%27%2C%27PA00099199%27%2C%27PA00099240%27%2C%27PA00099186%27%2C%27PA00135319%27%2C%27PA2B000015%27%2C%27PA2B000034%27%2C%27PA00099215%27%2C%27PA2B000040%27%2C%27PA00099236%27%2C%27PA00135324%27%2C%27PA2B000022%27%2C%27PA00099214%27%2C%27PA00132606%27%2C%27PA00099174%27%2C%27PA00125389%27%2C%27PA00099249%27%2C%27PA00099263%27%2C%27PA00135321%27%2C%27PA00099209%27%2C%27PA00099159%27%2C%27PA00099177%27%2C%27PA00099188%27%2C%27PA00099230%27%2C%27PA00099271%27%2C%27PA00099273%27%2C%27PA2B000035%27%2C%27PA00099196%27%2C%27PA2B000013%27%2C%27PA2B000011%27%2C%27PA2B000014%27%2C%27PA2B000020%27%2C%27PA2B001277%27%2C%27PA00099163%27%2C%27PA00099175%27%2C%27PA00099158%27%2C%27PA2B000037%27%2C%27PA00099122%27%2C%27PA00099091%27%2C%27PA2A000011%27%2C%27PA00099137%27%2C%27PA00099124%27%2C%27PA00099108%27%2C%27PA00099088%27%2C%27PA00099135%27%2C%27PA00099079%27%2C%27PA00099117%27%2C%27PA00099076%27%2C%27PA00099080%27%2C%27PA00099071%27%2C%27PA2A000007%27%2C%27PA00099247%27%2C%27PA00099250%27%2C%27PA00135326%27%2C%27PA00099232%27%2C%27PA2B000018%27%2C%27PA00099168%27%2C%27PA00099251%27%2C%27PA00099282%27%2C%27PA00099166%27%2C%27PA2B000009%27%2C%27PA00099191%27%2C%27PA00099155%27%2C%27PA00099276%27%2C%27PA00099212%27%2C%27PA00135318%27%2C%27PA00099207%27%2C%27PA00099252%27%2C%27PA00135325%27%2C%27PA00099225%27%2C%27PA00099253%27%2C%27PA00099270%27%2C%27PA00099182%27%2C%27PA00099203%27%2C%27PA00099195%27%2C%27PA00099218%27%2C%27PA00099241%27%2C%27PA00135323%27%2C%27PA00099234%27%2C%27PA00099169%27%2C%27PA00099242%27%2C%27PA00099172%27%2C%27PA00099222%27%2C%27PA2B000002%27%2C%27PA00099152%27%2C%27PA00099164%27%2C%27PA00099280%27%2C%27PA2B000029%27%2C%27PA00099170%27%2C%27PA00099185%27%2C%27PA00135322%27%2C%27PA2B000031%27%2C%27PA00099274%27%2C%27PA2B000019%27%2C%27PA00099180%27%2C%27PA2B000005%27%2C%27PA2B000010%27%2C%27PA00099208%27%2C%27PA00099129%27%2C%27PA00099121%27%2C%27PA00132600%27%2C%27PA00132604%27%2C%27PA00135316%27%2C%27PA00099144%27%2C%27PA00135315%27%2C%27PA2A000006%27%2C%27PA00099136%27%2C%27PA00132602%27%2C%27PA00099094%27%2C%27PA00099110%27%2C%27PA00099140%27%2C%27PA00099089%27%2C%27PA00132597%27%2C%27PA2A000014%27%2C%27PA00099130%27%2C%27PA00099072%27%2C%27PA00099081%27%2C%27PA00099106%27%2C%27PA00099127%27%2C%27PA00099138%27%2C%27PA00099134%27%2C%27PA00132599%27%2C%27PA2A000008%27%2C%27PA00099139%27%2C%27PA2A000003%27%2C%27PA00099062%27%2C%27PA2A000015%27%2C%27PA00099097%27%2C%27PA00099109%27%2C%27PA2A000005%27%2C%27PA00099219%27%2C%27PA00099211%27%2C%27PA00099269%27%2C%27PA00099285%27%2C%27PA00099233%27%2C%27PA00099183%27%2C%27PA00099254%27%2C%27PA00099244%27%2C%27PA00099201%27%2C%27PA00099265%27%2C%27PA00125390%27%2C%27PA00132605%27%2C%27PA2B000027%27%2C%27PA00099279%27%2C%27PA00099220%27%2C%27PA00099239%27%2C%27PA00099231%27%2C%27PA00099187%27%2C%27PA00099178%27%2C%27PA2B000016%27%2C%27PA00099223%27%2C%27PA2B000003%27%2C%27PA00099150%27%2C%27PA2B000038%27%2C%27PA00099245%27%2C%27PA2B000033%27%2C%27PA00099171%27%2C%27PA00099261%27%2C%27PA00099283%27%2C%27PA2B000017%27%2C%27PA00099260%27%2C%27PA00099259%27%2C%27PA00099268%27%2C%27PA00099151%27%2C%27PA00099125%27%2C%27PA00099075%27%2C%27PA00099092%27%2C%27PA00132601%27%2C%27PA00099090%27%2C%27PA00099123%27%2C%27PA00099146%27%2C%27PA00099101%27%2C%27PA00099107%27%2C%27PA00099068%27%2C%27PA00099073%27%2C%27PA00099102%27%2C%27PA00132596%27%2C%27PA00099133%27%2C%27PA00099069%27%2C%27PA00099061%27%2C%27PA2A000013%27%2C%27PA00099066%27%2C%27PA00099060%27%2C%27PA2A000004%27%2C%27PA00099128%27%2C%27PA00099148%27%2C%27PA00099112%27%2C%27PA00099096%27%2C%27PA00099120%27%2C%27PA00099077%27%2C%27PA00099205%27%2C%27PA00099221%27%2C%27PA2B000008%27%2C%27PA00099238%27%2C%27PA00099284%27%2C%27PA00099286%27%2C%27PA00099248%27%2C%27PA00099197%27%2C%27PA00099200%27%2C%27PA00099256%27%2C%27PA00099229%27%2C%27PA00099237%27%2C%27PA00099217%27%2C%27PA2B000136%27%2C%27PA00125392%27%2C%27PA00099154%27%2C%27PA00099255%27%2C%27PA00099189%27%2C%27PA00099165%27%2C%27PA00099281%27%2C%27PA00099267%27%2C%27PA00099224%27%2C%27PA00099157%27%2C%27PA00099216%27%2C%27PA00099228%27%2C%27PA2B000004%27%2C%27PA2B000007%27%2C%27PA00125388%27%2C%27PA00099213%27%2C%27PA2B000006%27%2C%27PA2B000012%27%2C%27PA00099263%27%2C%27PA00135317%27%2C%27PA00099173%27%2C%27PA00099278%27%2C%27PA00099162%27%2C%27PA00099158%27%2C%27PA00099287%27%2C%27PA2B000026%27%2C%27PA00099278%27%2C%27PA00099246%27%2C%27PA2B000028%27%2C%27PA00099208%27%2C%27PA00099262%27%2C%27PA00099080%27%2C%27PA00099145%27%2C%27PA00099085%27%2C%27PA00099099%27%2C%27PA2A000009%27%2C%27PA00099087%27%2C%27PA00132598%27%2C%27PA00099115%27%2C%27PA00099070%27%2C%27PA2A000010%27%2C%27PA00099082%27%2C%27PA00099100%27%2C%27PA00099143%27%2C%27PA00099086%27%2C%27PA2A000021%27%2C%27PA00099131%27%2C%27PA00099132%27%2C%27PA00132838%27%2C%27PA00099242%27%2C%27PA00099179%27%2C%27PA00125391%27%2C%27PA2B000030%27%2C%27PA00099153%27%2C%27PA00099176%27%2C%27PA00099204%27%2C%27PA00099198%27%2C%27PA00099277%27%2C%27PA2B000036%27%2C%27PA00099277%27%2C%27PA00099235%27%2C%27PA00135320%27%2C%27PA2B000023%27%2C%27PA00099149%27%2C%27PA00099210%27%2C%27PA00099202%27%2C%27PA00099246%27%2C%27PA00099206%27%2C%27PA00099161%27%2C%27PA00099249%27%2C%27PA00125393%27%2C%27PA00099243%27%2C%27PA00099258%27%2C%27PA00099226%27%2C%27PA2B000032%27%2C%27PA00099184%27%2C%27PA00099275%27%2C%27PA00099193%27%2C%27PA00099264%27%2C%27PA2B000001%27%2C%27PA2B000025%27%2C%27PA00099190%27%2C%27PA00099160%27%2C%27PA00099227%27%2C%27PA00135327%27%2C%27PA2B000024%27%2C%27PA2B000021%27%2C%27PA00099192%27%2C%27PA00099194%27%29%29%0A%20%20%7D%20%0A%20%20%7D%0A%0A">la
	requête en question sous ce lien</a>, activer le lien puis
	exécuter).</p>
</div>
<div id="sdfootnote6"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote6sym" href="#sdfootnote6anc">6</a><a class="western" href="https://fr.wikipedia.org/wiki/Palaghju">https://fr.wikipedia.org/wiki/Palaghju</a></p>
</div>
<div id="sdfootnote7"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote7sym" href="#sdfootnote7anc">7</a><a class="western" href="http://fr.dbpedia.org/page/Palaghju">http://fr.dbpedia.org/page/Palaghju</a></p>
</div>
<div id="sdfootnote8"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote8sym" href="#sdfootnote8anc">8</a><a class="western" href="http://fr.dbpedia.org/page/Roger_Grosjean">http://fr.dbpedia.org/page/Roger_Grosjean</a>
	.</p>
</div>
<div id="sdfootnote9"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote9sym" href="#sdfootnote9anc">9</a><a class="western" href="https://fr.wikipedia.org/wiki/Roger_Grosjean">https://fr.wikipedia.org/wiki/Roger_Grosjean</a></p>
</div>
<div id="sdfootnote10"><p class="sdfootnote"><a class="sdfootnotesym" name="sdfootnote10sym" href="#sdfootnote10anc">10</a><a class="western" href="https://www.idref.fr/068999836">https://www.idref.fr/068999836</a></p>
</div>
