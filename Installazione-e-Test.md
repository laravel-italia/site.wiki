## Installazione (Docker/LaraDock)

Nel caso in cui tu voglia usare Docker, consiglio l'uso di [LaraDock](https://github.com/LaraDock/laradock) per velocizzare il processo di preparazione dell'ambiente di lavoro.

Innanzitutto, clona in una cartella a piacimento il [repository](https://github.com/laravel-italia/site) del sito.

```bash
git clone https://github.com/laravel-italia/site nome_cartella
```

Clona, in un'altra cartella a piacere (il modo più veloce è come sottodirectory di quella appena creata), LaraDock.

```bash
cd nome_cartella
git clone https://github.com/LaraDock/laradock
```

a questo punto, **cambia il valore di `DB_HOST` in `mysql` nel file `.env.example`**.

Fatto questo, entra nella cartella `laradock` ed esegui il comando

```bash
docker-compose up -d nginx mysql
```

per avviare l'applicazione. Entra quindi nella shell del container Workspace tramite

```bash
docker execute -it laradock_workspace_1 bash
```
e da qui, esegui:

```bash
composer install
tools/install-laradock
```

**Nota:** *allo stato attuale chiamare Composer dallo script di installazione sta dando qualche problema. La procedura verrà aggiornata a problema risolto.*

Sei pronto a lavorare!

## Installazione (Vagrant/Homestead Improved)

Nel caso in cui tu voglia usare Vagrant, consiglio l'uso di [Homestead Improved](https://github.com/Swader/homestead_improved), un'ottima versione modificata di Laravel Homestead ancora più semplice da usare di quella "classica".

Clona nella cartella del progetto (generalmente "Project") il [repository](https://github.com/laravel-italia/site).

A questo punto, scegli un indirizzo ip per la macchina virtuale ed inseriscilo in `Homestead.yaml`, e modifica il valore del primo elemento in `sites`:

```yml
ip: "192.168.4.4"

...

sites:
    - map: laravel-italia.dev
      to: /home/vagrant/Code/Project/public
```

Dopo aver avviato la macchina ed effettuato l'accesso al suo interno via SSH (con `vagrant ssh`), da linea di comando esegui...

```bash
tools/install
```

ed aspetta qualche minuto. Questo tool da linea di comando preparerà tutto l'ambiente di sviluppo ed installerà le dipendenze necessarie, con Composer ed NPM. Infine, eseguirà `gulp` per compilare gli asset da usare nel frontend del sito.

Et voilà! La tua copia in locale di Laravel-Italia è pronta per essere usata.

## Testing

Il progetto conta svariati test per verificare che tutto funzioni correttamente. Al momento sono disponibili degli unit test dei singoli componenti ed alcuni integration test. Per avviarli, usa i seguenti comandi:

```bash
$ phpunit # avvia tutti i test
$ phpunit --testsuite="Unit" # avvia gli unit test
$ phpunit --testsuite="Integration" # avvia gli integration test
```

In futuro non mi dispiacerebbe creare qualche test sull'interfaccia, per assicurarmi di volta in volta che le nuove aggiunte non vadano a rompere ciò che già esiste. Aggiornerò questa pagina in caso di sviluppi.