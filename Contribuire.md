Fa davvero piacere sapere che c'è gente che vuole contribuire a Laravel-Italia! D'altronde, è anche il motivo per cui ho messo tutto open source.

L'idea è quella di tenere un livello di qualità del codice sempre alto o comunque consistente. Di conseguenza, ci sono alcune cose da tenere a mente.

- Che si tratti di un bug, o che si tratti di una nuova feature, è **obbligatoria** la presenza di test che confermino il lavoro svolto. Il "ma funziona" non basta, ovviamente;
- Le commit DEVONO essere atomiche il più possibile. In questo modo la code review è decisamente più semplice da portare a termine;
- Il codice deve essere pulito e deve rispettare lo [Stile di Scrittura PSR-2](http://www.php-fig.org/psr/psr-2/it/). Esiste [PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) che può darti una mano, usalo. Esistono anche degli [helper](https://github.com/FriendsOfPHP/PHP-CS-Fixer#helpers) per vari IDE ed Editor. Meglio di così!
- Un Bug va segnalato tramite la label "bug";
- Una proposta di nuova feature va discussa usando la label "question", se non è stata ancora approvata;