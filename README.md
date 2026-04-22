## Maree Artistiche: quando il genere segue la cronologia

## DOI

## Descrizione
Questo lavoro analizza **la relazione tra la dimensione temporale e i generi delle opere d'arte in Italia**, trasformando un dataset di metadati estratti da *Wikidata* in una narrazione visiva e statistica. L'indagine ha evidenziato come la gestione dei metadati possa influenzare pesantemente la lettura statistica di una collezione, rivelando una gestione temporale spesso approssimativa che utilizza gli anni tondi non come indicatori cronologici puntuali ma come contenitori amministrativi per opere di datazione incerta o prive di autore. Sebbene la presenza di anacronismi storici confermi la natura artificiale di questi picchi statistici, l'analisi condotta sui macro-generi ha permesso di riscattare la validità del dato iconografico per il 1600, mentre per le opere catalogate sotto l'anno 1700 la produzione non sembra rispecchiare le reali tendenze estetiche dell'epoca, suggerendo che tale data funga da mero contenitore cronologico per lavori realizzati in precedenza e ancora legati a tematiche di arte sacra. 
## Le fasi del progetto
Ho strutturato il lavoro in **tre fasi principali**, partendo da una gestione critica della variabilità cronologica. Poiché il dataset riportava spesso intervalli temporali anziché date puntuali, ho scelto di adottare la convenzione storiografica che identifica l'anno di produzione con l'estremo superiore dell'intervallo, ovvero il momento in cui l'opera viene completata e resa fruibile. Nella seconda fase, elaborando i dati, ho riscontrato una distribuzione anomala caratterizzata da picchi di produzione in corrispondenza degli anni tondi (1600, 1700, 1800). Analizzando nel dettaglio il segmento del 1600, ho constatato che questa concentrazione statistica derivava da una precisa convenzione catalografica: l'assegnazione sistematica all'inizio del secolo per tutte quelle opere di autori ignoti o con datazione incerta.Per verificare se tali volumi riflettessero un'effettiva coerenza storica, nella terza fase ho proceduto a un accorpamento dei generi. Ho raggruppato le opere in macro-categorie basate su contenuti, soggetti e titoli, così da confermare o smentire l'appartenenza dei lavori al secolo in questione su base iconografica. Infine, ho applicato la medesima procedura al picco del 1700, confrontando i risultati per determinare se la natura di questi raggruppamenti fosse puramente amministrativa o legata alle reali tendenze estetiche dell'epoca.
## Risultati
* Un dataset pulito e organizzato meglio.
* Una linea temporale che indica l'evoluzione della produttività di opere d'arte in Italia.
* Indagine sui picchi di produzione, per verificare la reale datazione delle opere.
* Delineazione di generi più approfonditi e precisi al fine di collocare cronologicamente nel modo corretto le opere.
## Fonte dei dati
Il dataset utilizzato è stato estratto da Wikidata, contiene i metadati descrittivi di opere d'arte visiva localizzate in Italia.
(https://raw.githubusercontent.com/dhdmch/2025-2026/refs/heads/main/data/vapod/data.csv).
Le variabili sono così considerate:
| Variabile | Tipo |	Definizione | Esempio |
| :------- | :--- | :--------- | :------ |
|     id   |	str | ID dell'opera | http://www.wikidata.org/entity/Q428274	 |
| titolo | str | Titolo dell'opera | Ritratto di Fedra Inghirami, detto Fedra |
| artisti | str | Artista che ha eseguito l'opera | Raffaello Sanzio (maschio) |
| data_creazione | int | Data di produzione dell'opera | 1510 |
| generi | str | Tipologia di opera | Ritratto |
| luoghi | str | Luogo fisico di conservazione dell'opera | Galleria Palatina |
| collezioni | str | Collezione di cui fa parte l'opera | Galleria Palatina
| contenuti | str | Contenuto dell'opera | libro; carta; scrittura; strabismo |
| movimenti | str | Movimento artistico dell'opera | Alto Rinascimento |
| soggetti | str | Soggetto dell'opera | Tommaso Inghirami 	|
| altezza | float | Altezza dell'opera | 91.0 |
| larghezza | float | Larghetta dell'opera | 61.0 |
## Metodi e strumenti
Il progetto è stato sviluppato in un ambiente Google Colab utilizzando il linguaggio di programmazione Python. Lo strumento principale utilizzato per la manipolazione, l'analisi e la visualizzazione dei dati è la libreria Pandas. 
*Tra gli strumenti anche l'utilizzo di Google Gemini*
## Responsabili 
* Laura Felicetti
## Licenza 
I dati di input e il codice di output sono rilasciati sotto licenza [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
