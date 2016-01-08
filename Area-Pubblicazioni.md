L'area pubblicazioni include tutto quello che riguarda, appunto, la pubblicazione di articoli, serie e tutto ciò che è strettamente correlato.

Precisamente, per **Area Pubblicazioni** si intende.

* la gestione (pubblicazione, aggiunta, modifica, cancellazione e così via) di **Articoli**;
* la gestione (pubblicazione, aggiunta, modifica, cancellazione e così via) di **Serie**;
* il caricamento di **Media** da inserire negli articoli;
* la gestione delle **Categorie** alle quali associare, di volta in volta, gli articoli;

### Articoli

Gli articoli sono un po' il perno di tutta l'area pubblicazioni. D'altronde, stiamo parlando di un sito che prevede la pubblicazione di articoli!

Riguardo un articolo, possiamo dire che:

* ha un titolo;
* ha un corpo, il suo contenuto;
* ha un estratto e una metadescription associati;
* deve essere associato ad una o più categorie;
* può (oppure no) essere associato ad una serie;
* ha ovviamente un autore (un utente);

Un articolo può essere creato da un amministratore, oppure da un editor.

Com'è facile supporre, un editor potrà aggiungere articoli e modificarli. La pubblicazione e la cancellazione invece sono prerogative del solo amministratore. In questo modo c'è una maggiore sicurezza nella loro gestione.

Gli articoli aggiunti che devono essere pubblicati vengono messi in una coda apposita.

![](images/review-queue.png)

Una volta approvati questi diventano visibili anche ai lettori.

### Categorie

Nulla di davvero complesso: ogni articolo può essere associato ad una o più categorie. Queste categorie vengono create dal pannello di controllo, che possiede un'area apposita. Le categorie possono essere gestite solo ed esclusivamente dall'amministratore del sito.

### Serie

A volte, un articolo non basta a raccontare e spiegare determinati concetti. In casi come questi, si crea una serie. Si tratta di un semplice raggruppamento, facoltativo (un articolo, come già detto, può fare o non far parte di una serie).

Anche per quanto riguarda la serie, è l'amministratore a decidere come gestirle, quando crearle, quando pubblicarle o meno.

### Media

Per facilitare la scrittura di articoli è stata implementata una sezione, nel pannello di amministrazione, dedicata all'upload di nuovi media sul sito. Al momento la cosa è stata concepita appositamente per le immagini, visto che è possibile caricare solo jpeg o png, al massimo di 2 MB.

L'accesso all'upload dei media è aperto anche agli editor: non solo quindi agli amministratori.

## Dove trovo il codice?

Tutto il codice relativo a quest'area si può trovare nei seguenti model:

* _Article_;
* _Category_;
* _Media_;
* _Series_;

ed in tutti i repository, factory, observer e relativi test correlati.