In questa sezione riporterò un po' di dettagli riguardanti le scelte effettuate in termini grafici. Un minimo indispensabile, tanto da capire su cosa si sta lavorando e non così tanto da andare fuori tema.

## Template del Sito

Da scrivere...

## Template del Pannello di Amministrazione

Avevo bisogno di qualcosa di semplice ma funzionale ad un pannello di amministrazione basilare. Per questo motivo, ho optato per l'eterno e sempre fedele [SB Admin 2](http://startbootstrap.com/template-overviews/sb-admin-2/), gratuito ed open source. Ho scelto di usare bower per gli asset, che come hai visto nella pagina di installazione, provvede ad installarli con un semplice comando senza che tu debba fare altro.

Ho creato quindi delle view apposite, tutte raggruppate nella directory `resources/views/admin`. Per comodità, ho realizzato innanzitutto la view di base `blank.blade.php`, che ho poi copiato e modificato per costruire tutte le altre. L'ho lasciata in caso di aggiunte future: avere una base di partenza sulla quale fare affidamento è sempre la cosa migliore.

Avrai notato che ogni view deriva da un'altra, principale. La puoi trovare in `resources/views/admin/master/layout.blade.php`. Parte tutto da qui. Sempre nella cartella `resources/views/admin`, inoltre, troverai una sottocartella `includes` nella quale ho aggiunto due ulteriori view:

* `menu.blade.php`, contenente il menu presente nella sidebar;
* `messages.blade.php`, contenente tutti vari layout da usare per mostrare le varie comunicazioni all'utente. Dagli errori ai messaggi di conferma;

## Altri Dettagli

### Editor Markdown

Per la stesura di articoli, così come nel forum, viene usato il markdown come linguaggio di formattazione dei testi. Per questo motivo, ho deciso di cercare un editor più convincente e comodo del precedente.

Ho trovato [https://github.com/NextStepWebs/simplemde-markdown-editor](https://github.com/NextStepWebs/simplemde-markdown-editor), semplice ma decisamente soddisfacente ed adatto allo scopo.