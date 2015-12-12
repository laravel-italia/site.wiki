L'idea è quella di tenere un livello di qualità del codice sempre alto o comunque consistente. Di conseguenza, ci sono alcune cose da tenere a mente.

**Questo elenco verrà sicuramente aggiornato, procedendo con i lavori.**

## Su Github

- un Bug va segnalato tramite la label "bug", se possibile specificando gli step per riprodurlo;
- una proposta di nuova feature va discussa usando la label "idea". Una volta accettata, copia il repository sul tuo account e proponi il tuo lavoro aprendo una nuova pull request, inserendo il riferimento della issue per maggiore completezza;

## Il Codice

- Che si tratti di un bug o di una nuova feature, è **obbligatoria** la presenza di test che confermino il lavoro svolto. Il "ma funziona" non basta, ovviamente;
- Le commit DEVONO essere atomiche il più possibile. In questo modo la code review è decisamente più semplice da portare a termine;
- Il codice deve essere pulito e deve rispettare lo [Stile di Scrittura PSR-2](http://www.php-fig.org/psr/psr-2/it/). Aiutati con [questo pre-commit hook](https://gist.github.com/jwage/b1614c96ea22ccaf68b7);