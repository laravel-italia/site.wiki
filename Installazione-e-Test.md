## Installazione

Per l'installazione, l'approccio migliore è usare [Homestead Improved](https://github.com/Swader/homestead_improved).

Nella cartella del progetto, dopo aver clonato questo repository:

```bash
$ composer install
$ php artisan migrate
```

## Testing

```bash
$ phpunit # avvia tutti i test
$ phpunit --testsuite="Unit" # avvia gli unit test
$ phpunit --testsuite="Integration" # avvia gli integration test
```

***

[Torna alla Home](Home)