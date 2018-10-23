_Architettura interna e funzionamento di pff2_

## MVC

Lo sviluppo di un'applicazione pff è strettamente correlato al pattern architetturale MVC. Per maggiori informazioni sul pattern ed una sua presentazione vedere [questa pagina su Wikipedia](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) e [questo articolo](http://www.codinghorror.com/blog/2008/05/understanding-model-view-controller.html).

## Routing

### Parametri (GET/POST)

Per passare parametri tramite una richiesta GET è possibile usare due metodi (possono essere usati anche contemporaneamente):

1. Passagio dei parametri tramite parametri HTTP GET
```
http://www.sito.it/controller/azione?param0=1&param1=sushi
```
2. Passaggio di parametri inseriti nella URL
```
http://www.sito.it/controller/azione/params0/params1
```

All'interno di un controller:

Si accede ai parametri POST passati ad un controller tramite l'array standard PHP **$_POST**

Si accede ai parametri GET tramite il metodo del controller **$this->getParam($index, $errorMessage, $errorCode)**. Il primo parametro rapprensenta l'indice del parametro che si desidera ottenere. Il parametro può essere un intero (per i parametri posizionali inseriti nella URL), oppure una stringa (per i parametri HTTP GET). Il secondo e terzo parametro sono opzionali e servono a specificare il comportamento del sistema nel caso il parametro richiesto non esistesse: il metodo infatti lancerà un'eccezione con il messaggio di errore ed il codice specificati. Di default viene lanciata un'eccezzione 404 da gestire come un errore HTTP 404.

Ad esempio per una richiesta del tipo:
```
http://www.sito.it/controller/azione/param0/param1?id=5&name=john
```
l'array **$this->_params** conterrà:
```
[0]      => "param0"
[1]      => "param1"
["id"]   => 5
["name"] => "john"
```
In un controller:
```php
<?php
$myParam = $this->getParam(0);
echo $myParam; // stampa "param0"

$myParam = $this->getParam("name");
echo $myParam; // stampa "john"

$myParam = $this->getParam(11111, "This is an error message", 500);
// Lancia un'eccezione con codice 500 e messaggio "This is an error message"
```

## Configuration

All your config files are located in **app/config** folder

## Viste e Layouts

## View

Una View è un oggetto che rappresenta l'output verso il browser dei dati costruiti attraverso il controller ed il modello.

All'interno di un'azione di un controller è possibile creare una View tramite la factory **FView**

```php
<?php
$myView = \pff\Factory\FView::create('view.php', $this->_app);
```

Il primo prarametro è il nome del file di template precedentemente creato all'interno della cartella app/views (è possibile specificare un percorso con directories come _nomeController/view.php_ se si desidera mantenere le viste divise per controller). Il secondo parametro è un riferimento all'istanza di App.

Il file template puà essere php puro oppure un file template Smarty. Se il file di template Smarty è stato creato con l'estensione **.tpl** il sistema lo riconoscerà automaticamnte. I templates Smarty vanno inseriti nella cartella _app/views/smarty/templates_.

Esempio di un template in php puro:

```php
<div>
    <p>Sono un template PHP!</p>
    <p><?=$var?></p>
</div>
```

Esempio di un templarte in Smarty:

```smarty
<div>
    <p>Sono un template Smarty!</p>
    <p>{$var}</p>
</div>
```

Entrambi i templates fanno la stessa cosa: creano una \<div\> con all'interno due \<p\>; il primo con una stringa fissa, mentre il secondo con il contenuto della variabile $var. All'interno di un'azione di un controller, per settare il contenuto di variabili usate dai file di template, è necessario settarle tramite:

```php
<?php
$myView->set('var', 'Valore che si vuole dare alla variabile $var nei templates');
```

Il primo parametro è il nome della variabile che verrà usata all'interno del template file ($var in questo caso); il secondo parametro è il contenuto che le si vuole assegnare. Questa operazione andrà effettuata per ogni variabile usata nel template.

Terminato l'assegnamento delle variabili si inserisce la View nella coda di rendering del controller. Tutte le viste che sono state aggiunte in questo modo andranno a formare (nell'ordine nel quale sono state aggiunte) l'output dell'applicazione.

```php
<?php
$this->addView($myView);
```

Non sono necessarie ulteriori operazioni per visualizzare i files di template.

All'interno di un **template** è possibile inserire l'output di un azione diversa (anche di un altro controller) utlizzando:

```php
<p>
    <?php $this->renderAction('nomecontroller', 'azione', array(5,12))?>
</p>
```

Oppure per un template smarty

```smarty
<p>
    {renderAction controller=nomeController action=azione params=array(5,12)}
</p>
```

Nell'esempio il tag \<p\> è riempito con l'output dell'azione _azione_ del controller _nomecontroller_, a cui vengono passati i parametri 5 e 12 (ovvero l'output che potreste vedere alla richiesta http://www.sito.com/nomecontroller/azione/5/12). __Si deve prestare attenzione a non creare loop infiniti di rendering annidati!__

### Layouts

Un Layout è un tipo speciale di View da usare quando si desidera mantenere la stessa struttura di una pagina per diversi controllers.

All'interno di un'azione di un controller è possibile creare un Layout tramite la factory **FLayout**

```php
<?php
$myLayout = \pff\FLayout::create('layout.php', $this->_app);
```

Come per una vista il template può essere scritto in php puro (come nell'esempio), oppure in Smarty

Ad un Layout è possibile associare una o più Views che verrano poi mostrate all'interno dello stesso Layout con uno speciale comando da inserire nel file template. Si crea una View normalmente e la si associa al Layout in questo modo:

```php
<?php
$view = \pff\FView::create('my_view.tpl', $this->_app);
$myLayout->addContent($view);
```

Se fosse necessario settare delle variabili si procede come con una normale View

```php
<?php
$myLayout->set('nomeVar', $someVar);
```

Infine si aggiunge il Layout alla coda di rendering

```php
<?php
$this->addView($myLayout);
```

Un Layout è un tipo di View, è quindi possibile compiere qualsiasi operazione sia valida per una View.

Nel template del layout, per specificare dove utilizzare la View associata, si deve inserire un segnaposto:

```php
<p>
    <?php $this->content();?>
</p>
```

oppure in un template Smarty

```smarty
<p>
    {content index=0}
</p>
```

Il metodo content accetta come parametro un intero che rappresenta l'indice (a partire da 0) della View da inserire. Se avete associato due View al Layout la prima verrà mostrata tramite

```php
<?php $this->content(0)?>
```

Oppure in Smarty

```smarty
{content index=0}
```
Mentre la seconda con

```php
<?php $this->content(1)?>
```

Oppure in Smarty

```smarty
{content index=1}
```

Il metodo ha come parametro di default lo 0 (zero), non sarà quindi necessario specificare nessun tipo di parametro nel caso si voglia inserire una sola View;

## Public folder

All'interno della cartella **app/public** e nelle sue sottocartelle, sono contenute tutte le risorse statiche dell'applicazione. Per fare riferimento a queste risorse all'interno dell'applicazione è necessario usare un URI assoluto come ad esempio
```
http://www.sito.com/app/public/css/stile_print.css
```

## Moduli

## Hooks

## Helpers

Un helper è un insieme di funzioni di supporto allo sviluppo della propria applicazione.

Per poter usare le funzioni definite all'interno di un helper è necessario caricare l'helper tramite un'istanza di HelperManager

```php
<?php
$this->_app->getHelperManager()->load('nome_helper');
```
Dopo aver caricato l'helper sarà possibile utilizzare tutte le funzioni che sono state definite al suo interno.
