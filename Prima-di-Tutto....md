L'idea è quella di tenere un livello di qualità del codice sempre alto o comunque consistente. Di conseguenza, ci sono alcune cose da tenere a mente.

**Questa pagina verrà sicuramente aggiornata, procedendo con i lavori.**

## Su Github

- un bug verrà identificato con la label "bug". Se sei tu a segnalare un bug, specifica gli step per riprodurlo;
- Usa dei messaggi di commit significativi, se il lavoro che stai facendo è molto corposo allora valuta anche la separazione del tutto in più commit. Velocizzerai la review;
- Per i messaggi di commit **usa l'inglese**. Nel codice vero e proprio l'italiano viene usato solo nei doc block, per ovvi scopi dimostrativi. Per tutto il resto si usa l'inglese;

## Il Codice

- Che si tratti di un bug o di una nuova feature, è **obbligatoria** la presenza di test che confermino il lavoro svolto. Il "ma funziona" non basta, ovviamente;
- Il codice deve essere pulito e deve rispettare lo [Stile di Scrittura PSR-2](http://www.php-fig.org/psr/psr-2/it/). Aiutati con [questo pre-commit hook](https://gist.github.com/jwage/b1614c96ea22ccaf68b7);