In questa pagina verranno raccolte tutte quelle piccole feature implementate nel periodo successivo al primo deploy del sito, e quindi non necessariamente documentate.

Come leggere questa pagina? Semplice: le aggiunte verranno divise tra quelle relative al front del sito e quelle relative al pannello di amministrazione. Per ogni aggiunta verranno linkate le commit, in modo tale da vedere cosa è stato effettivamente fatto.

## Generale

* [Passaggio a Laravel 5.3](https://github.com/laravel-italia/site/commit/ca3ed5619d1ce6c338853d3ab269419bfbfc333d);

## Pannello di Amministrazione

### Schermata di Preview di un Articolo

1. [Aggiunta della schermata di preview](https://github.com/laravel-italia/site/commit/b7336ff7eefa502de91c646371f4088c58af5694);
2. [Redirect verso la pagina di modifica di un articolo dopo la sua creazione](https://github.com/laravel-italia/site/commit/677a418fc39ad555687f92f01446c458a42fd204);

### Possibilità di Gestire dei Template per gli Articoli

Volevo avere la possibilità di creare, modificare o cancellare dei template da usare al volo per la creazione degli articoli delle rubriche.

1. [Creazione della migration per l'aggiunta della tabella dei template](https://github.com/laravel-italia/site/commit/c000f4d604200bced077310ee232f6bc92b87b74);
2. [Creazione del model e relativo repository, con i vari test](https://github.com/laravel-italia/site/commit/af9d5103ec53eeeb429d0c399309c893f198c363);
3. [Implementazione della creazione, modifica e cancellazione di template](https://github.com/laravel-italia/site/commit/03a60d8ccc779a899ffb6428a3a2d1c441392907);
4. [Integrazione dei template con le schermate di creazione e modifica di un articolo](https://github.com/laravel-italia/site/commit/1ab43ebe4b4faebd31dcc2cc4e61011efa63987f);

## Front del Sito

Niente... per ora.

## Altri

### Invio degli Articoli Pubblicati su Slack

Con questa implementazione, ogni giorno verranno inviati su Slack (canale #general) tutti gli articoli che sono stati pubblicati quel giorno, dalla mezzanotte al momento in cui il comando viene eseguito.

* [Implementazione di un metodo ad-hoc dal repository degli articoli](https://github.com/laravel-italia/site/commit/385c07f1624bfc7409e60426e76afdee425e7499);
* [Creazione della notifica e specifica della destinazione](https://github.com/laravel-italia/site/commit/a14a6528613114181274aafc2a8de4143c097861);
* [Costruzione del Console Command](https://github.com/laravel-italia/site/commit/2f84a04caf4ae5228b8db13ea02d0f7ef95dd9ad);