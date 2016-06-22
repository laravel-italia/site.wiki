Nel realizzare la nuova versione del portale, ho tenuto innanzitutto in considerazione la necessità di avere un codice pulito, testato e funzionante. Per portare questo ordine ho diviso le responsabilità in modo tale da permettere, ad ogni classe, di effettuare una cosa, ed una soltanto.

In questa pagina cercherò di spiegare al meglio come ho proceduto, e che ragionamento di base ho fatto per arrivare a quello che vedete.

## Ad Ognuno il Suo Compito!

In Laravel ma non solo, soprattutto in un'applicazione basilare, si tende spesso a **delegare tutto al model oppure ai controller**. "Fat models, skinny controllers" e viceversa insomma. Tuttavia, non è l'approccio giusto in molti casi, incluso questo. Ho deciso quindi di creare vari tipi di classi, ognuno con la propria responsabilità.

Nel codice di Laravel-Italia troveremo svariate classi. Ognuna di queste classi ha una certa responsabilità, e questa responsabilità può essere facilmente compresa dal proprio nome.

Iniziamo da un tipo di classe che già conosciamo.

### Model

I model, in questo progetto, vengono sollevati da quasi tutti i loro incarichi rispetto a quella che è la "normalità". Sono delle entità. Non capiterà mai di richiamare un model per salvare dei dati direttamente sul database, così come non creeremo mai un nuovo record usando il metodo `save()` da un punto qualsiasi dell'applicazione, a nostro piacimento.

Ad ogni modo, i model che vedremo in giro nel codice, a volte, potranno implementare comunque alcune logiche di base, se queste coinvolgono SOLO l'entità stessa. Ad esempio, si veda il metodo `publish()` della classe `Article`.

```php
/**
 * @param $publicationDate
 */
 public function publish($publicationDate)
 {
     $this->published_at = $publicationDate;
 }
```

oppure, il metodo `isPublished` della stessa classe.

```php
/**
 * @return bool
 */
public function isPublished()
{
    return !is_null($this->published_at);
}
```

Un po' di logica quindi, seppur minima, c'è. Da notare comunque che si tratta di logica di business: il metodo `save()` non verrà comunque richiamato dopo la pubblicazione, ma poco dopo sul repository degli articoli. Poco più in basso, una spiegazione di cosa sono i repository.

In altri casi è necessario solo un semplice assegnamento di una proprietà. Rimanendo sull'esempio dell'articolo, nel caso in cui ci sia il bisogno di modificare il corpo di questo, basterà un semplice

```php
$article->body = "Bla bla bla...";
```

e nulla di più.

### Factory Methods

In applicazioni complesse vengono implementate spesso delle factory che si occupano di creare delle istanze fatte e finite di entità, in modo tale da averle già pronte come si deve in qualsiasi punto dell'applicazione, eliminando alla radice la necessità di pericolose ridondanze.

Tuttavia, in situazioni molto semplici (come la nostra) una Factory può essere un overkill. Allo stesso modo, però bisogna evitare di ripetere il codice per la creazione di un oggetto. Come fare? Semplice, con dei factory method: dei metodi interni alla classe che la preparano "al mondo esterno".

Ecco, ad esempio, quello della classe `Domain/User`, il nostro amministratore (o editor).

```php
    public static function fromNameAndEmailAndPassword($fullName, $emailAddress, $password)
    {
        $user = new self;

        $user->name = $fullName;
        $user->email = $emailAddress;
        $user->password = bcrypt($password);

        $user->is_confirmed = false;
        $user->confirmation_code = sha1(microtime().$user->email);

        $user->is_blocked = false;

        return $user;
    }
```

### Repository

Il repository è la classe che si occupa di interagire con il livello sottostante, quello di persistenza. Nel caso specifico di Laravel-Italia, con un database MySQL. Il repository è una sorta di "scatola magica" che "trasforma" un model in record sul database, e viceversa. Queste classi hanno una serie di metodi che permettono questo lavoro di trasformazione in modo molto vicino alle necessità del sito. Anche in questo caso, non ci saranno mai metodi di troppo, o in difetto.

Inoltre, i repository spesso espongono dei metodi che effettuano delle operazioni ben definite, per soddisfare le esigenze di business: nel caso della classe `ArticleRepository`, ad esempio, il metodo `findBySlug` cerca un articolo in base al suo slug.

> Nota: non mi dilungherò molto sui repository perchè... sono tutti documentati! Andando in `Domain/Repositories`, infatti, sarà possibile notare che ogni classe ha tutti i metodi documentati con una descrizione che spiega cosa fanno.

### Comandi

In alcune situazioni sono stati implementati dei comandi. **Ma cosa sono i comandi, e come funzionano?**

Un comando non è altro che una semplice classe che rappresenta una specifica azione. Ad esempio, è possibile trovare nella nostra codebase un comando chiamato `AssignRoleToUserCommand`. Cosa fa? Semplice: rappresenta l'assegnazione di un certo ruolo ad un certo utente.

Si badi alla forma: "rappresenta l'assegnazione" non vuol dire che effettua questa operazione. Ad effettuarla, infatti, è un'altra classe delegata a questa operazione, detta command handler. Nello specifico, parliamo di `AssignRoleToUserCommandHandler`.

Per Laravel-Italia, in alcuni casi, ho implementato dei comandi con i relativi handler. Non si tratta di operazioni complesse (oltre all'assegnazione di un ruolo c'è il recovery ed il reset della password di un utente) ma possono essere un ottimo spunto per imparare qualcosa di nuovo.

Se vuoi saperne di più, [ne ho parlato in modo abbastanza esaustivo qui](http://laravel-italia.it/articoli/implementare-un-command-bus-con-laravel-tactician).

### Controller e FormRequest

Qui non ci "inventiamo" nulla di nuovo. I Controller e le FormRequest esistono già in Laravel, e qui vengono usati come ci si aspetta.

Il controller non esegue altro che una certa logica relativa ad una certa route. La form request, invece, si occupa essenzialmente della validazione di una certa richiesta. Una richiesta può riguardare l'aggiunta di un nuovo articolo, l'aggiunta di una nuova serie, o il salvataggio di modifiche ad una categoria.

> Nota: come già successo per i Repository, ogni singolo controller è stato commentato in ogni suo metodo per una maggiore facilità di comprensione. Partire dal file `app/Http/routes.php` e risalire al rispettivo controller/action può essere un ottimo punto di inizio per comprendere al meglio il sistema.

### Observer

A volte si verificano delle situazioni in cui, a fronte di un certo evento, bisogna effettuare una certa operazione.

Un esempio classico: nel momento in cui viene cancellata una serie, c'è la necessità di cancellare anche tutti gli articoli ad essa correlati. Potremmo riscrivere il metodo `delete()` dell'entità `Series`, certo, ma non avrebbe molto senso. Non è una responsabilità della serie quella di cancellare i propri articoli!

Un Observer serve esattamente a questo. Possono essere trovati tutti in `app/Domain/Observers`.

> Nota: gli Observer si agganciano ai model di Eloquent. Tuttavia, ci sono alcuni eventi specifici non strettamente legati alle logiche dell'ORM. Si può accedere alla lista degli eventi (con i rispettivi handler correlati) guardando nel file `app/Providers/EventServiceProvider`.
