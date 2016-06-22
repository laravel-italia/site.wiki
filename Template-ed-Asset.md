In questa sezione riporterò un po' di dettagli riguardanti le scelte effettuate in termini grafici. Un minimo indispensabile, tanto da capire su cosa si sta lavorando e non così tanto da andare fuori tema.

> Importante: allo stato attuale, il template del pannello di amministrazione e quello vero e proprio del sito vengono installati in modi diversi. Il primo con Bower, il secondo con NPM. **Appena possibile verrà portato tutto verso NPM.**

## Template del Sito

Il template del sito, quello che vede ogni lettore al suo arrivo, è stato realizzato a mano da un grafico di fiducia e da un altro programmatore, per il frontend, che si è occupato di trasformare il PSD del grafico in pagine HTML pronte ad essere usate.

Tutto quello che riguarda questo template può essere trovato nella cartella `resources/assets`, nello specifico nelle cartelle `less` e `css`.

Tali file vengono compilati, uniti e minificati ogni volta che viene eseguito il comando `gulp`.

## Template del Pannello di Amministrazione

Avendo bisogno di qualcosa di semplice ma funzionale ad un pannello di amministrazione basilare, ho optato per l'eterno e sempre fedele [SB Admin 2](http://startbootstrap.com/template-overviews/sb-admin-2/), gratuito ed open source. Allo stato attuale usa bower per l'installazione. In futuro si passerà ad NPM.

Tutte le view sono raggruppate nella directory `resources/views/admin`. Per comodità, ho realizzato innanzitutto la view di base `blank.blade.php`, che ho poi copiato e modificato per costruire tutte le altre. L'ho lasciata in caso di aggiunte future: avere una base di partenza sulla quale fare affidamento è sempre la cosa migliore.

Avrai notato che ogni view deriva da un'altra, principale. La puoi trovare in `resources/views/admin/master/layout.blade.php`. Parte tutto da qui. Sempre nella cartella `resources/views/admin`, inoltre, troverai una sottocartella `includes` nella quale ho aggiunto due ulteriori view:

* `menu.blade.php`, contenente il menu presente nella sidebar;
* `messages.blade.php`, contenente tutti vari layout da usare per mostrare le varie comunicazioni all'utente. Dagli errori ai messaggi di conferma;

### Editor Markdown

Per la stesura di articoli, così come nel forum, viene usato il markdown come linguaggio di formattazione dei testi. Per questo motivo, ho deciso di cercare un editor più convincente e comodo del precedente.

Ho trovato [https://github.com/NextStepWebs/simplemde-markdown-editor](https://github.com/NextStepWebs/simplemde-markdown-editor), semplice ma decisamente soddisfacente ed adatto allo scopo.