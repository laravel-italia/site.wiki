Per **Area Utente** si intende tutta quella parte del sistema delegata alla gestione degli utenti. Dalla loro iscrizione alla conferma dell'account, passando per la modifica del profilo e l'accesso via social.

In questa pagina cercherò di spiegare, in modo il più dettagliato possibile, l'insieme delle operazioni che riguardano questa specifica area. Non scenderemo nei dettagli tecnici ma rimarremo solo sui concetti. Qui non vedrai codice.

### Iscrizione

Un utente potrà iscriversi a Laravel-Italia.it attraverso:

* una procedura di iscrizione classica, specificando il proprio nome, indirizzo email e password;
* una procedura di iscrizione tramite social network, a scelta tra Facebook, Github, Twitter e Google+;

Ovviamente, in caso di iscrizione tramite social non sarà necessario specificare altro, in quanto l'account verrà creato automaticamente.

### Conferma Account

Una volta creato l'account, in caso di iscrizione tradizionale questo dovrà essere confermato cliccando su un link inviato via email all'indirizzo specificato in fase di iscrizione.

Nel caso in cui venga fatta l'iscrizione tramite social, l'account risulterà automaticamente confermato e non sarà necessario affrontare step ulteriori.

### Modifica Profilo

Da questa schermata, l'utente potrà modificare i dettagli relativi al suo account, come la sua biografia, l'immagine del profilo e così via.

Il nome completo e l'indirizzo email, invece, non potranno essere modificati.

### Login

Direi che non ha bisogno di molte presentazioni. L'utente potrà autenticarsi inserendo indirizzo email e password, oppure eseguendo l'accesso tramite social network.

### Logout

Sarebbe troppo difficile da capire. Fai finta di non aver letto.

### Recovery & Reset

Nel momento in cui l'utente non ricorda la propria password per accedere al sito, può usare la funzionalità di recovery. Precisamente, consiste nell'invio di un indirizzo email contenente un token di sicurezza, necessario ad effettuare l'operazione di reset, ovvero di scelta di una nuova password.

Se l'utente ha effettuato l'iscrizione attraverso un social network, non sarà possibile avviare la procedura di recovery. Non avrebbe molto senso, se ci pensi.


## Ruoli

Ogni utente iscritto a Laravel-Italia.it ha un ruolo specifico. Precisamente, al momento sono previsti tre ruoli differenti:

* User;
* Editor;
* Administrator;

Come si può facilmente immaginare, l'User sarà l'utente finale, l'amministratore invece avrà l'accesso al pannello di amministrazione del sito. Riguardo al ruolo di Editor, invece, le differenze con l'admin verranno spiegate più avanti, nella sezione relativa all'Area Pubblicazioni.