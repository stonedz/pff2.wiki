_Documentazione dei moduli forniti con pff. Per informazioni sul loro utilizzo consultare [Architecture](Architecture)_

Oltre ai moduli presenti all'interno del framework, altri moduli sono disponibili tramite [composer](https://getcomposer.org).

## Auth
**Modulo per la gestione del sistema di autentificazione di utenti.**

Tramite questo modulo è possibile effettuare la procedura di login/logout e controllare se un utente si sia precedentemente loggato.

Dopo aver caricato il modulo un utente viene loggato nel sistema (all'interno di un controller)

```php
    $authModule->login($username, $pass, $this->_em);
```

I primi due parametri sono i dati di accesso forniti dall'utente (ad esempio attraverso un form). Il terzo parametro è l'EntityManager di Doctrine, necessario al modulo per recuperare l'utente dal DB. Il metodo restituisce **true** se le credenziali di accesso sono corrette, **false** altrimenti. Il modulo salverà una variabile nella sessione.

Per effettuare il logout

```
    $authManager->logout();
```

Infine per controllare se un utente si sia precedentemente loggato

```
    $authManager->checkAuth();
```

Restituisce **true** se l'utente è loggato, **false** altrimenti.

La configurazione del modulo è necessaria poiché si deve indicare al sistema il modo di recuperare i dati necessari all'autentificazione dell'utente.

```yaml
moduleConf:
  # Class name of the model for the User
  userModelClass: Test

  # Attribute name used as username
  usernameAttribute: username

  # Method of the class to get the encrypted password
  userGetPassword: getPassword

  # Password encryption algorithm
  passwordType: md5

  # name of the session's var
  sessionVarName: pff_logged

  # Use salt for password? The format to get the hash would be the concatenation hash(password+salt)
  useSalt: true

  # Method of the class to get the password salt
  userGetSalt: getPasswordSalt

```

## Automatic_header_footer
Modulo che si occupa di caricare automaticamente un header e/o un footer per ogni richiesta.

## Cookies
Cookies management (set/get operations with encrypted cookies).

## Encryption
Module to enctypt/decrypt.

## Exception_handler
This module manages PHP exceptions.

## Htmlpurifier
Modulo che integra HtmlPurifier all'interno di pff.

## Logger
Modulo per loggare messaggi verso diversi supporti.

## Multilanguage
Modulo per rilevare e gestire la lingua scelta dall'utente per la visualizzazione dell'applicazione.

## Network_helper
Modulo per effettuare chiamate in POST o GET verso applicazioni remote.

## Session
Modulo per la gestione delle sessioni.

## Mail
Modulo per l'invio delle mail, basato su SwiftMail.

Per settare il tipo di mail transport, bisogna editare il file di configurazione del modulo: settare "smtp" in "type" per utilizzare smtp, gli altri parametri sono autoesplicativi.

Una volta caricato il modulo, viene messo a disposizione un metodo sendmail che accetta 5 parametri obbligatori (destinatario, mittente, nome mittente, oggetto e corpo) e 1 opzionale (allegato).

## Tidy
Modulo che integra Tidy all'interno di pff.
