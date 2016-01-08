Per l'installazione in locale, la cosa migliore da fare è usare [Homestead Improved](https://github.com/Swader/homestead_improved), un'ottima versione modificata di Laravel Homestead ancora più semplice da usare di quella "classica".

Clona nella cartella del progetto (generalmente "Project") il [repository](https://github.com/laravel-italia/site).

A questo punto, modifica come segue il file `Homestead.yaml`.

```yml
---
ip: "192.168.4.4"
memory: 2048
cpus: 1
provider: virtualbox

folders:
    - map: .
      to: /home/vagrant/Code

sites:
    - map: laravel-italia.dev
      to: /home/vagrant/Code/Project/public

databases:
    - laravelitalia
    - laravelitalia_test
```

Rimuovi tutto il resto, non ti servirà. A questo punto, da linea di comando esegui...

```bash
# per installare le dipendenze...
$ composer install

# per installare gli asset...
$ bower install

# per configurare il database...
$ php artisan migrate
```

e via! Dovresti vedere tutto pronto all'uso su laravel-italia.dev.

## Testing

Il sito porta a corredo un insieme di test per verificare che tutto sul sito funzioni correttamente. Per avviarli, usa i seguenti comandi:

```bash
$ phpunit # avvia tutti i test
$ phpunit --testsuite="Unit" # avvia gli unit test
$ phpunit --testsuite="Integration" # avvia gli integration test
```

*Nota: se usi Homestead Improved, il file yaml di configurazione crea automaticamente un database separato per i test, chiamato appunto `laravelitalia_test`.* Assicurati di crearlo prima di avviare i test.