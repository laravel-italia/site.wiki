Nel realizzare la nuova versione del portale, ho tenuto innanzitutto in considerazione la necessità di avere un codice pulito, testato e funzionante. Per portare questo ordine ho diviso le responsabilità in modo tale da permettere, ad ogni classe, di effettuare una cosa, ed una soltanto.

In questa pagina cercherò di spiegare al meglio come ho proceduto, e che ragionamento di base ho fatto per arrivare a quello che vedete.

## Ad Ognuno il Suo

In un'applicazione basilare si tende, spesso, a delegare tutto al model. Il model crea l'istanza, si occupa della modifica, cancella, e così via... Tuttavia, non è l'approccio giusto in molti casi, incluso questo. Ho deciso quindi di creare vari tipi di classi, ognuno con la propria responsabilità.

Nel codice di Laravel-Italia troverete svariate classi. Ognuna di queste classi ha una certa responsabilità, e questa responsabilità può essere facilmente compresa dal proprio nome.

Iniziamo da una classe che già conosciamo.

### Model

I model, in questo progetto, vengono sollevati da quasi tutti i loro incarichi. Sono delle entità, e contengono dei dati. Non capiterà mai di richiamare un model per salvare dei dati direttamente sul database, così come non creeremo mai un nuovo record usando il metodo `save()` da un punto qualsiasi a nostro piacimento.

Il model, a volte, può implementare alcune logiche internamente, se queste coinvolgono solo l'entità stessa. Ad esempio, si veda il metodo `publish()` della classe `Article`.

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

Le logiche, seppur minime, ci sono.

In altri casi è necessario solo un semplice assegnamento di una proprietà. Rimanendo sull'esempio dell'articolo, nel caso in cui ci sia il bisogno di modificare il corpo di questo, basterà un semplice

```php
$article->body = "Bla bla bla...";
```

e nulla di più.

### Observer

A volte si verificano delle situazioni in cui, a fronte di un certo evento, bisogna effettuare una certa operazione.

Un esempio classico: i thread del forum hanno uno o più tag ad essi associati. Un tag viene cancellato, e con esso bisogna cancellare tutti i post che hanno SOLO quel tag associato (che, quindi, rimarrebbero senza alcuna associazione).

Un Observer serve esattamente a questo. Possono essere trovati tutti in `app/Entities/Observers`.

### Factory

Una factory si occupa di creare un model e restituirne l'istanza. Attenzione: non si occupa di salvarlo sul database. Tutto quello che fa è realizzare l'istanza, prendendo alcuni parametri in input. La scelta dei parametri non è casuale: rispecchia perfettamente le esigenze del sito stesso. Fa esattamente quello che deve fare, senza aggiungere fronzoli inutili e senza far mancare nulla.

**Nota:** non sempre, per ogni model, c'è una factory che si occupa di crearne l'istanza adatta. In caso di situazioni regolari e di semplici assegnamenti di valori, infatti, è stato predisposto un metodo statico all'interno del model che si occupa del lavoro di costruzione.

Esempio: `createFromName` in `Tag`.

```php
public static function createFromName($name)
{
    $tag = new self();

    $tag->name = $name;
    $tag->slug = Str::slug($tag->name);

    return $tag;
}
```

### Repository

Il repository è la classe che si occupa di interagire con il livello sottostante, quello di persistenza. Nel caso specifico di Laravel-Italia, con un database MySQL. Il repository è una sorta di "scatola magica" che "trasforma" un model in record sul database, e viceversa. I repository hanno una serie di metodi che permettono questo lavoro di trasformazione in modo molto vicino alle necessità del sito. Anche in questo caso, non ci saranno mai metodi di troppo, o in difetto.

### Controller e FormRequest

Qui non ci "inventiamo" nulla di nuovo. I Controller e le FormRequest esistono già in Laravel, e qui vengono usati come ci si aspetta.

Il controller non esegue altro che una certa logica relativa ad una certa route. La form request, invece, si occupa essenzialmente della validazione di una certa richiesta. Una richiesta può essere l'aggiunta di un nuovo articolo, l'aggiunta di una nuova serie, o il salvataggio di modifiche ad una categoria.