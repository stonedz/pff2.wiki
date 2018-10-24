_Un breve documento per iniziare ad utilizzare velocemete pff2._

## Project setup

   - Create e new directory
   - Install composer in the directory (or do a global composer install). See [here for the instructions](https://getcomposer.org/doc/00-intro.md).
 - Create a composer.json file with the following content:

```json
{
    "name": "company/project-name",
    "description": "",
    "minimum-stability": "beta",
    "license": "proprietary",
    "authors": [
        {
            "name": "",
            "email": ""
        }
    ],
    "require": {
        "stonedz/pff2": "~2",
        "stonedz/pff2-doctrine": "*"
    },
    "autoload": {
        "psr-4": {
            "pff\\models\\": "app/models",
            "pff\\controllers\\": "app/controllers",
            "pff\\services\\": "app/services"
        }
    }
}

```
 - Configure the file in the fields: "name", "authors.name", "authors.email"
 - Run <code>./vendor/bin/init</code>
 - Finally run <code>php composer.phar install</code>


## Configuration

La configurazione generale di pff è contenuta inella cartella **app/config/**

    app/config/
    ├── modules/
    ├── config.user.php
    └── routes.php

Nel file **config.user.php** è possibile specificare i dati per l'accesso al database:

```php
<?php
$pffConfig['databaseConfig'] = array(
    'dbname' => '',
    'user' => '',
    'password' => '',
    'host' => '',
    'driver' => '',
);
```
Per maggiori informazioni e per una lista di driver supportati è possibile consultare la [documentazione di doctrine](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html). Per l'utilizzo di un database MySQL il campo driver dovrà avere il valore **pdo_mysql**

Dopo la connessione al database è possibile caricare i moduli che si intendono utilizzare:

```php
<?php
$pffConfig['modules'] = array(
    'main_layout,
    'exception_handler'
);
```
In questo esempio è stato deciso di caricare solamente il modulo **main_layout**, che si occupa di utilizzare automaticamente un layout per le azioni, ed il modulo **exception_handler** per la gestione delle eccezioni. I moduli di pff si trovano nella cartella **src/modules**; per caricare automaticamente un modulo ad ogni richiesta, basta inserire il nome della cartella del modulo nell'array **$pffConfig['modules']**.

Tutti i files sono PHP quindi è necessario che dopo aver apportato dei cambiamenti ai files, essi non contengano errori di sintassi PHP. Nel caso lo si ritenesse opportuno è possibile creare nuove variabili di configurazione aggiungendo un nuovo campo all'array **$pffConfig[]**

```php
<?php
$pffConfig['newVar'] = "value"
```
Il file **app/config/routes.php** contiene le routes specifiche dell'applicazione. Rappresentano le eccezioni alla procedura di [routing automatica](Architecture) di pff.

La cartella **app/config/modules/** contiene, divisi in sottocartele, i files di configurazioe dei moduli. Si tratta di semplici files yaml che modificano il comportamento del modulo secondo le vostre esigenze.

## Utilizzo

Dopo aver configurato il sistema potete inziare a scrivere la vostra applicazione. Fare riferimento alla pagina [Architecture](Architecture) per maggiori informazioni.
