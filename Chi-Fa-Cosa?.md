Laravel-Italia.it 3.0 presenta una struttura ben definita, che non lascia molto spazio (per scelta) ad interpretazioni eccessivamente libere e quindi sporche.

* Controller;
* FormRequest;
* Repository;
* Factory;
* Services;
* Model;

## Controller

Il controller non fa altro che eseguire una logica specifica collegata ad una route.

## FormRequest

Una FormRequest ha lo specifico compito di gestire la validazione di una certa richiesta. Se la richiesta è effettivamente valida, allora si può procedere.

## Repository

Il repository si occupa della persistenza di un model, sia in fase di recupero dati che in fase di salvataggio di questi. Generalmente, il suo scopo è duplice:

* prendere in input un Model e salvarlo, in caso di persistenza;
* prendere in input una serie di informazioni e restituire uno o più Model (Collection), in caso di recupero;

## Factory

Le factory hanno lo scopo di costruire in modo complesso e completo i vari model da usare all'interno del sistema. Tutte le logiche di creazione di un nuovo model vengono centralizzate in un factory, mai altrove.

## Model

Il model è l'entità vera e propria. Non viene mai direttamente usata nel codice per operazioni di insert, update o delete. A questo ci pensa il repository. Se possibile,  il model ingloba alcune piccole logiche nel momento in cui queste siano strettamente legate al model stesso e a nessun altro.

Esempio: il metodo `setNewPassword` del model `User`, oppure `confirm()` sempre della stessa classe.