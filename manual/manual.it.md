# Manuale d'uso di Shopp-y

Shopp-y tiene i tuoi prodotti, i negozi che li vendono e una lista della spesa, e ti avvisa quando sei vicino a un negozio dove hai qualcosa da comprare. Tutto resta sul telefono e nelle destinazioni di backup che scegli.

Altre lingue: [English](manual.en.md) · [Deutsch](manual.de.md) · [Français](manual.fr.md) · [Lëtzebuergesch](manual.lb.md)

## Per iniziare

### Installazione e aggiornamenti

Shopp-y non è sul Play Store. Installa l'APK dell'ultima versione dalla [pagina delle versioni](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Android chiede una volta di permettere l'installazione di app da quella fonte.

Poi l'app si aggiorna da sola. Cerca una nuova versione quando la apri (al massimo ogni 3 ore) e una volta al giorno. Per ogni nuova versione compare una notifica una sola volta; toccandola si apre **Impostazioni > Aggiornamenti e info**, dove la scarichi e la installi. Lì puoi anche controllare a mano o disattivare la ricerca.

### Passare dal vecchio Shopp-y al nuovo

Shopp-y ha un nuovo nome interno, quindi per Android è un'altra app. Un vecchio Shopp-y non può aggiornarsi al nuovo: l'aggiornamento finisce con un errore. Il passaggio va fatto una volta su ogni dispositivo:

1. Nel vecchio Shopp-y fai un backup (**Impostazioni > Backup > Esegui backup ora**) e controlla che indichi "verificato ✓".
2. Installa il nuovo dalla [pagina delle versioni](https://github.com/yank555-lu/shopp-y-releases/releases/latest). Ora sul telefono ci sono entrambe le app; la nuova parte vuota.
3. Nella nuova, ripristina quel backup con **Un file...** e controlla che ci sia tutto.
4. Disinstalla il vecchio Shopp-y. Fino ad allora entrambe mandano gli avvisi dei negozi.
5. Nella nuova, reimposta le destinazioni di backup con le loro password e consenti posizione e notifiche.

Se i tuoi backup vanno solo su un server, copia prima il file più recente sul telefono, oppure aggiungi quella destinazione nella nuova app e ripristina da lì.

### Primo avvio

Una breve visita guidata (9 pagine) spiega l'essenziale: negozi, prodotti, lista, acquisto automatico, controllo salute, avvisi, impostazioni e backup. La pagina degli avvisi ha due pulsanti per consentire sempre la posizione e le notifiche. Puoi rivederla quando vuoi da **Impostazioni > Aggiornamenti e info > Mostra la visita guidata**. Questo manuale si apre da **Impostazioni > Aggiornamenti e info > Manuale d'uso**.

### Le quattro schede

| Scheda | A cosa serve |
| --- | --- |
| Lista | Cosa comprare, spuntato mentre fai la spesa |
| Prodotti | Tutto ciò che compri, con foto, unità, categoria, negozi, codice a barre e acquisto automatico |
| Negozi | Dove compri, con posizione e zona di avviso |
| Impostazioni | Aspetto, comportamento della lista, avvisi, catalogo, backup, aggiornamenti |

Scorri a sinistra o a destra su una scheda per passare alla successiva o alla precedente.

### Permessi

| Permesso | Perché | Senza |
| --- | --- | --- |
| Posizione (durante l'uso) | Riconoscere il negozio in cui sei, distanze, "negozi vicini" | Le liste mostrano tutti i negozi, senza distanze |
| Posizione (sempre) | Avvisi dei negozi e rimozione quando esci da un negozio | Nessun avviso dei negozi |
| Notifiche | Avvisi dei negozi, avvisi di aggiornamento | Nessuna notifica |
| Installa app sconosciute | Installare gli aggiornamenti dall'app | Installare le nuove versioni a mano |

Scattare foto e scansionare codici a barre non richiede il permesso della fotocamera: l'app della fotocamera e Google Play Services fanno il lavoro e restituiscono solo il risultato.

## Lista della spesa

La scheda Lista mostra solo i prodotti segnati come necessari, ognuno con la quantità voluta. Quello che resta da comprare è in alto; gli articoli presi scendono, sbiaditi, in una parte sotto finché non vengono rimossi.

### Scegliere un negozio

Il campo **Negozio** in alto filtra la lista:

- **Tutti i negozi** mostra tutto.
- **Negozi entro xx km** mostra solo gli articoli venduti in un negozio entro la distanza impostata (da 1 a 200 km, predefinito 10). Compare solo se il telefono conosce la sua posizione.
- **Un solo negozio** (il più vicino per primo, con la distanza) mostra solo quello che vende.

All'apertura la lista sceglie il negozio nella cui zona ti trovi. Altrimenti sceglie "Negozi entro xx km" se la posizione è nota, e "Tutti i negozi" se non lo è. Aperta da un avviso di negozio, mostra quel negozio. Quando entri nella zona di un negozio, o torni nell'app mentre ci sei, la lista passa a quel negozio. Un negozio resta nel menu finché ha articoli sulla lista, anche quelli già presi: non sparisce quindi quando prendi l'ultimo. I prodotti senza negozio compaiono solo sotto "Tutti i negozi".

### Spuntare

- **Tocca** un articolo per segnarlo come preso. Se ne restano più di uno, Shopp-y chiede quanti ne hai presi, con la casella "Lascia gli altri nella lista" (attiva di default).
- **Tocca un articolo preso** per rimetterlo tra quelli da comprare. Shopp-y chiede prima, così un tocco per sbaglio non annulla nulla; se ne hai presi più di uno, scegli anche quanti rimettere.
- **Tieni premuto** un articolo per aprire il prodotto.
- Un prodotto preso in un negozio è preso ovunque.
- Ogni riga mostra la foto, il nome con la categoria sotto in grigio (assente in "Raggruppato per categoria", dove il titolo la indica già), e a destra la quantità con l'abbreviazione dell'unità ("1,5 kg") in un riquadro arrotondato. Il link web è nella pagina del prodotto (pressione lunga).

### Scansionare per spuntare

Il pulsante di scansione (in basso a destra) legge un codice a barre con la fotocamera. Cerca in tutta la lista, qualunque negozio sia scelto.

| Scansioni | Cosa succede |
| --- | --- |
| Un prodotto nella lista | Spuntato, come toccandolo |
| Un prodotto già preso | Un breve messaggio lo dice |
| Un prodotto che hai, non nella lista | Una finestra chiede quanti ne hai presi e lo aggiunge già spuntato. Se sei nella zona di un negozio che non lo vende ancora, viene proposto "Venduto anche da (negozio)" (spuntato) |
| Un codice a barre sconosciuto | Propone di creare un nuovo prodotto con il codice già inserito, cercato su Open Food Facts, e il negozio in cui sei già spuntato |

### Ordinare e raggruppare

Il pulsante di ordinamento offre **Categoria**, **Raggruppato per categoria** e **Nome**. Raggruppato mostra intestazioni di categoria comprimibili con un conteggio; in questa modalità compare in alto il pulsante "Comprimi / espandi tutto". La scelta iniziale si imposta in **Impostazioni > Visualizzazione > Ordinamento predefinito**; una scelta fatta nella scheda vale finché l'app non viene chiusa. Le viste raggruppate possono partire con tutte le categorie aperte o chiuse.

### Rimuovere gli articoli presi

Gli articoli presi vengono tolti dalla lista (i prodotti restano nel catalogo):

- ogni giorno a un'ora fissa (Impostazioni, predefinito 04:00),
- quando esci dalla zona di un negozio (Impostazioni, serve la posizione sempre),
- o subito con il pulsante di rimozione in alto.

## Prodotti

La scheda Prodotti è il tuo catalogo: tutto ciò che compri, nella lista o no.

### L'elenco dei prodotti

- Ogni riga mostra la foto (o l'icona della categoria), l'unità ("per confezione", o "per 300 g" se il prodotto ha una quantità abituale) e, se l'acquisto automatico è attivo, la cadenza ("1 confezione ogni 15 giorni").
- Il filtro **Negozio** in alto mostra solo i prodotti di un negozio, dei negozi vicini ("Negozi entro xx km", predefinito) o **Tutti i negozi**. Parte dal negozio in cui ti trovi, come la scheda Lista. La ricerca guarda sempre tutti i prodotti.
- Il pulsante carrello a destra mette la **quantità abituale** del prodotto nella lista della spesa (1, se non ne scegli un'altra, es. 300 g), e **+ / -** aggiungono o tolgono quella quantità. Sotto, il prodotto esce dalla lista. Tocca il numero per scriverlo. Fino a 9999; le unità con "Quantità con decimali" accettano anche 1,5 o 0,25. Per le unità con "Quantità solo da digitare" (es. grammi), il carrello apre subito la finestra per scrivere la quantità e si vede solo il numero, senza + / -; toccalo per cambiarlo.
- Una riga rossa **Manca: ...** segnala i prodotti senza negozio, unità o categoria.
- **Ordina** per categoria (intestazioni comprimibili con conteggio, più "Comprimi / espandi tutto") o per nome.
- **Cerca** (lente) trova nome, codice a barre, categoria, unità e nomi dei negozi, senza badare a maiuscole o accenti. Più parole restringono: "cactus latte" trova il latte venduto da Cactus.

### La pagina del prodotto

Toccando un prodotto si apre la sua pagina in lettura: foto, un contatore "Nella lista della spesa", categoria, unità, quantità abituale, la cadenza dell'acquisto automatico con la prossima data, codice a barre, i negozi che lo vendono, la sezione **Salute** (vedi Controllo salute) e un pulsante **Apri link**. La matita apre la modifica. Tocca la foto per vederla a schermo intero: pizzica per ingrandire, tocca due volte per ingrandire un punto (e di nuovo per tornare indietro), e chiudila con il pulsante indietro rotondo o trascinando la foto verso il basso. Scorrere verso il basso chiude anche la pagina, ma solo se era già in cima all'inizio del gesto; scorrendo fino in cima ci si ferma lì.

### Aggiungere e modificare

Il pulsante **+** aggiunge un prodotto. Campi:

| Campo | Note |
| --- | --- |
| Codice a barre (EAN) | Scansionalo o scrivilo, poi **Cerca** su Open Food Facts (e le banche dati sorelle per cosmetici, cibo per animali e altri prodotti) |
| Foto | **Scatta foto** con la fotocamera, o scegline una dal telefono |
| Nome | Obbligatorio |
| Categoria | Le tue categorie, ognuna con un'icona |
| Unità | Bottiglia, confezione, kg ... la tua lista. In Impostazioni > Catalogo > Unità, spunta "Quantità con decimali (es. 1,5)" per kg o l; le altre restano numeri interi. L'**Abbreviazione** di un'unità (max. 3 caratteri, es. kg, pz) appare accanto alle quantità nella lista. Spunta "Quantità solo da digitare" per le unità dove + / - hanno poco senso (es. grammi) |
| Quantità abituale | Ciò che il pulsante carrello mette nella lista e che + / - aggiungono o tolgono, es. 300 g di carne. 1 di default |
| Acquisto automatico | Vedi sotto |
| Link web | Per i prodotti comprati online |
| Disponibile presso | Scegli un negozio nel menu (il più vicino per primo) e tocca **+**; ripeti per ogni negozio che lo vende. Il cestino toglie un negozio |
| Salute | Zuccheri, sale, grassi, grassi saturi, bevanda, allergeni, tracce, additivi. Compilati dalla ricerca; da completare o correggere a mano (vedi Controllo salute) |

Per un nuovo prodotto, la ricerca riempie subito i campi vuoti, e una finestra elenca i campi che contengono già qualcos'altro. Per un prodotto esistente, la finestra elenca ogni modifica, dati di salute compresi, con il valore vecchio e quello nuovo (i campi vuoti mostrano "–"). I campi modificati a mano partono non spuntati, gli altri spuntati. Annulla mantiene i tuoi valori; il codice a barre viene sempre mantenuto. Per i prodotti con codice a barre, i valori modificati a mano appaiono nel colore d'accento con un piccolo segno di penna che scarabocchia (le foto hanno una cornice sottile), nella pagina di modifica e in quella del prodotto; una nota "inserito manualmente" in fondo spiega il segno. I prodotti il cui codice a barre non è noto a Open Food Facts non hanno segni; la loro pagina mostra "Non presente in Open Food Facts" sotto il codice a barre, e l'aggiornamento settimanale continua a controllare. Riprendere un valore da Open Food Facts toglie il segno.

Le foto vengono ridotte a massimo 1024 pixel e salvate in JPEG, così occupano poco spazio. Niente viene salvato finché non tocchi la spunta; tornando indietro con modifiche non salvate, l'app chiede se annullarle (anche per i negozi, le carte fedeltà e le destinazioni di backup). Il cestino elimina il prodotto e torna all'elenco.

### Acquisto automatico

L'acquisto automatico mette un prodotto nella lista a cadenza fissa, per esempio un sensore ogni 15 giorni.

- Imposta **Ogni** (un numero), il **periodo** (giorni, settimane, mesi, anni), la **quantità ogni volta** e la data del **prossimo acquisto**.
- In quella data il prodotto va nella lista. La data seguente è la precedente più il periodo, indipendentemente da quando l'hai comprato davvero.
- Se è ancora nella lista alla data seguente, la quantità si somma.
- Cambia la prossima data per riallineare la cadenza, per esempio dopo aver sostituito qualcosa in anticipo.

## Negozi

Un negozio ha un nome, un indirizzo, una posizione sulla mappa e una zona intorno. La zona serve agli avvisi, a riconoscere il negozio in cui sei e alla rimozione quando esci.

### L'elenco dei negozi

- Ogni riga mostra l'indirizzo e quanto dista il negozio (in linea d'aria). Uno spillo barrato vuol dire che il negozio non ha ancora una posizione.
- **Ordina** per distanza (predefinito), nome o indirizzo.
- **Cerca** trova nome e indirizzo.

### Aggiungere e modificare un negozio

1. Tocca **+** (o la matita nella pagina di un negozio).
2. Usa **Trova negozio** su OpenStreetMap: scrivi un nome per cercare intorno a te, o tocca il pulsante della posizione per i negozi vicini. Scegliendo un risultato si compilano nome, indirizzo e posizione.
3. Oppure compila a mano: scrivi l'indirizzo, o tocca la mappa dove si trova il negozio (si apre sulla tua posizione, o sulla zona predefinita delle impostazioni), poi trascina il punto centrale sull'ingresso.
4. Imposta la zona: trascina la maniglia del raggio sulla mappa o usa il cursore (da 30 a 2000 m, predefinito 150 m).
5. Se vuoi, scrivi una **Nota**, per esempio gli orari o un numero di telefono. Quando questo negozio è scelto nella Lista, un pulsante (i) in alto mostra la nota.
6. Se vuoi, scegli la **Carta fedeltà** del negozio. **Mostra la carta quando sono qui** si attiva da solo quando ne scegli una; disattivalo se non ti serve (vedi Carte fedeltà).
7. Se vuoi, aggiungi una foto (scattata o scelta) e disattiva le **Notifiche** per i negozi da cui non vuoi avvisi.
8. Tocca la spunta per salvare.

Le mappe mostrano la tua posizione come un punto blu, dentro un cerchio azzurro grande quanto la precisione della posizione. Il pulsante in basso a destra sposta la mappa sulla tua posizione.

La mappa ha un pulsante a schermo intero. Il cestino elimina il negozio e torna all'elenco; i prodotti restano, perdono solo quel negozio.

### La pagina del negozio

Toccando un negozio si apre la sua pagina: foto, la nota, indirizzo, distanza, una mappa (toccala per andarci con qualsiasi app di mappe) e se gli avvisi sono attivi, con la grandezza della zona. Tocca la foto per vederla a schermo intero: pizzica per ingrandire, tocca due volte per ingrandire un punto (e di nuovo per tornare indietro), e chiudila con il pulsante indietro rotondo o trascinando la foto verso il basso. Scorrere verso il basso chiude anche la pagina, ma solo se era già in cima all'inizio del gesto; scorrendo fino in cima ci si ferma lì.

Se il negozio ha una carta fedeltà, la pagina la mostra con codice a barre e numero (toccala per vederla a schermo intero), e indica se la carta viene mostrata nella zona.

**Prodotti di questo negozio** apre la scheda Prodotti filtrata su quel negozio, con i suoi pulsanti + / -. Usalo a casa per riempire la lista prima di andarci.

## Avvisi dei negozi

Quando entri nella zona di un negozio che vende qualcosa della tua lista, Shopp-y mostra "x articoli da comprare". Toccando l'avviso si apre la lista su quel negozio.

- Gli avvisi richiedono la posizione **sempre** e le notifiche permesse. **Impostazioni > Spesa** mostra entrambe e porta alla schermata giusta di Android. Se manca qualcosa, nelle Impostazioni sotto **Spesa** compare "Gli avvisi dei negozi non funzionano", e la Lista mostra una riga: toccala per rimediare, o chiudila se non vuoi avvisi. Lo stesso succede se la posizione del telefono è disattivata.
- Ogni negozio ha il suo canale di notifica, così puoi impostarne suono e importanza in Android (**Impostazioni > Spesa > Avvisi dei negozi > Suono e importanza per negozio**).
- Un negozio con le **Notifiche** disattivate non avvisa mai.
- **Avviso solo nella zona** (attivo di default) toglie l'avviso quando esci, o quando lì non c'è più niente da comprare. Disattivato: l'avviso resta finché non lo scorri via.
- **Riporta l'avviso se scartato** (attivo, solo con l'impostazione sopra) e **Riporta la carta fedeltà se scartata** (attivo): le versioni recenti di Android permettono di scorrere via ogni notifica. Così un avviso o una carta scartati per errore riappaiono subito finché sei nel negozio. L'app controlla prima la tua posizione: se sei già uscito, avviso e carta spariscono come se avessi lasciato la zona. Quando cambi la posizione o il raggio di un negozio, l'app controlla anche dove sei: fuori dalla nuova zona avviso e carta spariscono, dentro appaiono. Nella zona, toccare l'avviso apre la lista e lo lascia al suo posto.
- **Rimuovi quando lascio un negozio** toglie gli articoli presi di quel negozio quando esci.

Gli avvisi sono precisi quanto la posizione del telefono: dai a un negozio una zona di almeno 100-150 m.

## Carte fedeltà

Tieni le tue carte fedeltà in Shopp-y e mostrale alla cassa senza frugare nel portafoglio.

### Aggiungere una carta

1. Apri **Impostazioni > Catalogo > Carte fedeltà** e tocca **+**.
2. Dai un nome alla carta (per esempio la catena di negozi).
3. Tocca il pulsante di scansione in **Numero della carta** e inquadra il codice a barre della carta. Numero e tipo di codice vengono compilati. Puoi anche digitare il numero e scegliere il **Tipo di codice a barre** stampato sulla carta (EAN-13 se non sei sicuro); un'anteprima mostra il codice come apparirà.
4. Se vuoi, aggiungi una foto della carta e scegli il suo **Colore** (un colore pronto o **Personalizzato…**). Se la foto mostra il codice a barre, l'app lo legge: un numero vuoto viene compilato, e un numero diverso viene proposto con **Usa**.
5. Tocca la spunta per salvare.

### Usare una carta nei negozi

Nella pagina di modifica di un negozio, scegli la carta in **Carta fedeltà**. Più negozi possono condividere la stessa carta, così tutti i negozi di una catena usano una sola carta.

- **Nella lista:** quando nel menu è scelto un solo negozio e ha una carta, in alto appare un pulsante carta. Mostra la carta a schermo intero, disegnata come una vera carta nel suo colore su sfondo nero, sempre in orizzontale (in un verso o nell'altro). Codice a barre e numero stanno su un riquadro bianco. Tocca la carta per girarla e vedere la sua foto, se ne ha una. Trascinala verso il pulsante indietro rotondo per chiuderla. Lo schermo va alla luminosità massima e resta acceso, così lo scanner della cassa può leggerlo.
- **Mostra la carta quando sono qui:** una notifica con il codice a barre della carta resta finché sei nella zona del negozio e sparisce quando esci. Toccala per aprire la carta a schermo intero. Funziona anche quando gli avvisi dei prodotti del negozio sono disattivati. Servono gli stessi permessi degli avvisi dei negozi, e appare solo quando entri nella zona.
- Tutte le notifiche delle carte condividono un unico canale, **Carte fedeltà**, che imposti in Android in un solo punto.

Eliminare una carta la toglie da tutti i negozi che la usavano. Le carte e le loro foto fanno parte dei backup.

## Controllo salute

Il controllo salute ti avvisa quando un prodotto contiene qualcosa che vuoi evitare: troppo zucchero o sale, un allergene o un additivo. È pensato per chi ha il diabete, allergie o altre esigenze alimentari. Tutto è spento finché non lo attivi in **Impostazioni > Controllo salute**.

> **Importante:** Il controllo salute è un aiuto pratico, non uno strumento di sicurezza. Tutti i dati sulla salute (valori nutrizionali, allergeni, tracce e additivi) provengono da Open Food Facts, una banca dati aperta compilata da volontari. Possono essere mancanti, non aggiornati o sbagliati, e ogni avviso dell'app si basa su di essi. L'assenza di un avviso non significa mai che un prodotto sia sicuro. Shopp-y non è un parere medico e non sostituisce l'etichetta, il tuo medico o il tuo dietologo. L'app è fornita così com'è, senza alcuna garanzia, e i suoi autori declinano ogni responsabilità per le decisioni prese con essa.

Quando attivi la prima opzione (anche dopo aver spento tutto), Shopp-y mostra questo testo e ti chiede di toccare **Ho capito**.

### Cosa può controllare

| Cosa | Opzioni |
| --- | --- |
| Zuccheri, sale, grassi, grassi saturi | Attivane uno, poi scegli **Avvisa se**: Ne contiene, Moderato o alto, Alto (predefinito), o Più di un numero di grammi per 100 g |
| Allergeni | Spunta uno qualsiasi dei 14 allergeni che le etichette nell'UE devono indicare. **Avvisa anche per le tracce** (attivo di default) avvisa anche quando un allergene spuntato compare solo in "può contenere tracce di" |
| Additivi | Spunta quelli comuni (coloranti, conservanti, edulcoranti ...) o scrivi altri numeri E, come E330. E150 copre da E150a a E150d |

Basso, moderato e alto seguono i valori "semaforo" britannici, usati anche da Open Food Facts. Per lo zucchero: basso fino a 5 g, alto oltre 22,5 g per 100 g. Le bevande usano la metà di questi limiti, per 100 ml.

### Quando avvisa

- Quando metti un prodotto nella lista (da 0 con il pulsante **+**), e quando lo spunti o lo scansioni in negozio. Una finestra elenca gli avvisi: **Continua comunque** prosegue, **Annulla** si ferma.
- **Avvisa quando** sceglie dove succede: salvando un nuovo prodotto, mettendo un prodotto nella lista e prendendolo (tocco o scansione). Tutti e tre sono attivi di default.
- I prodotti con un avviso mostrano un piccolo segnale rosso nelle schede Lista e Prodotti.
- La pagina del prodotto ha una sezione **Salute** con ciò che si sa: nutrienti con il loro livello, allergeni, tracce e additivi. Ciò che controlli compare per primo, in rosso.

### Da dove vengono i dati

I dati sulla salute vengono da Open Food Facts quando cerchi un codice a barre. Li inseriscono dei volontari, quindi possono mancare o essere sbagliati. "Non noto" vuol dire che nessuno li ha inseriti, non che il prodotto è sicuro. Shopp-y non è un consiglio medico: controlla sempre l'etichetta.

Se Open Food Facts non conosce un prodotto, apri **Salute** in fondo alla sua pagina di modifica e inserisci tu i valori o gli allergeni.

### Tenere i dati aggiornati

**Aggiorna i dati dei prodotti** (ogni settimana di default, ogni giorno, o spento) aggiorna da Open Food Facts i prodotti che hanno un codice a barre, solo in Wi-Fi. Vengono aggiornati nome, foto, link e dati sulla salute, ma mai un campo che hai modificato a mano. **Aggiorna ora** lo fa subito, con qualsiasi connessione, e mostra a che punto è.

Scegli il **Giorno** (per ogni settimana) e l'**Ora**, di default domenica alle 02:00. Se il telefono non è in Wi-Fi in quel momento, l'aggiornamento parte appena lo è. Sotto sono indicati data e ora dell'ultimo aggiornamento. Con **Sincronizzazione** su «Anche con dati mobili» non aspetta il Wi-Fi (possono esserci costi).

Per aggiornare subito un prodotto, tocca la lente accanto al suo codice a barre nella pagina di modifica. Ogni modifica è elencata con il valore vecchio e quello nuovo; i campi modificati a mano partono non spuntati.

Nomi, foto e link dei prodotti creati prima del controllo salute contano come modificati a mano.

Quando nel controllo salute non è attivo nulla, le sezioni Salute nelle pagine del prodotto e di modifica sono nascoste. I dati sulla salute restano salvati e continuano a essere aggiornati, quindi tornano tutti appena attivi qualcosa.

## Impostazioni

La scheda Impostazioni è un menu breve. Ogni voce mostra cosa è impostato e apre la sua pagina:

| Pagina | Impostazione | Predefinito |
| --- | --- | --- |
| Visualizzazione | Chiaro, scuro, nero o segui il sistema | Segui il sistema |
| Visualizzazione | Quando il sistema è scuro, usa: scuro o nero (solo con segui il sistema) | Scuro |
| Visualizzazione | Orientamento: rotazione automatica, verticale, orizzontale 90°, orizzontale 270° | Rotazione automatica |
| Visualizzazione | Formato data: automatico (secondo la lingua; il lussemburghese usa GG/MM/AAAA), GG/MM/AAAA, GG.MM.AAAA, AAAA-MM-GG, MM/GG/AAAA | Automatico |
| Visualizzazione | Colori dallo sfondo (Android 12+) | Disattivato |
| Visualizzazione | Colore principale: un colore pronto o **Personalizzato…** (nascosto se i colori dallo sfondo sono attivi) | Arancione |
| Visualizzazione | Inglese, francese, tedesco, lussemburghese, italiano o segui il sistema | Segui il sistema |
| Visualizzazione | Ordinamento iniziale delle schede Lista, Prodotti e Negozi; le viste raggruppate partono aperte o chiuse | Categoria, Raggruppato (aperto), Distanza |
| Controllo salute | Per cosa ricevere avvisi, e ogni quanto aggiornare i dati dei prodotti (vedi Controllo salute) | Tutto spento, aggiornamento settimanale |
| Catalogo | Categorie (nome + icona), Unità e Carte fedeltà | |
| Spesa | Rimuovi gli articoli barrati ogni giorno, all'ora scelta (tocca la riga) | Attivo, 04:00 |
| Spesa | Rimuovi quando lascio un negozio | Attivo |
| Spesa | Negozi vicini: la distanza di "Negozi entro xx km" | 10 km |
| Spesa | Permessi di posizione e notifiche, suono e importanza per negozio | |
| Spesa | Avviso solo nella zona | Attivo |
| Spesa | Riporta l'avviso / la carta fedeltà se scartati | Attivo |
| Spesa | Zona predefinita della mappa: dove si aprono le mappe quando la tua posizione non è nota (sposta e ingrandisci, poi Salva) | Non impostata (mondo intero) |
| Blocco dell'app | Chiedere il dito, il viso o il PIN del telefono, e quando bloccare di nuovo (vedi Blocco dell'app) | Disattivato |
| Backup | Destinazioni, orari, ripristino (vedi Backup) | |
| Aggiornamenti e info | Cerca aggiornamenti ogni giorno, Controlla ora, Installa | Attivo |
| Aggiornamenti e info | Mostra la visita guidata, Manuale d'uso, Informazioni su Shopp-y | |

Tutte le impostazioni finiscono nel backup, comprese le destinazioni di backup, ma le loro password solo se cripti i backup.

### Blocco dell'app

Con **Blocca l'app**, Shopp-y si apre solo con il tuo dito, il tuo viso o il PIN del telefono, chiesti da Android. Quando esci dall'app, si blocca di nuovo dopo il tempo scelto, all'inizio 1 minuto. Ciò che stavi scrivendo è ancora lì dopo lo sblocco. Anche l'elenco delle app recenti non ne mostra l'immagine (prima di Android 13, allora non sono possibili nemmeno gli screenshot). Il telefono deve avere un proprio blocco schermo. Gli avvisi dei negozi e le notifiche delle carte fedeltà continuano a funzionare senza sbloccare, codice a barre della carta compreso. Toccandone una si apre l'app, che prima chiede.

## Backup e ripristino

Ogni backup è un file zip chiamato `shoppy-AAAAMMGG-HHMMSS.zip` (`shoppy-auto-AAAAMMGG-HHMMSS.zip` quando è fatto dopo una modifica). Contiene un file YAML leggibile (`shoppy.yaml`) con tutti i prodotti, negozi, categorie, unità, lo stato della lista, gli acquisti automatici e le impostazioni (compresi lingua e controllo aggiornamenti) e le destinazioni di backup, più una cartella `images/` con tutte le foto.

### Destinazioni

Aggiungine quante vuoi in **Impostazioni > Backup > Aggiungi destinazione**; ogni backup va a tutte.

| Tipo | Cosa inserisci |
| --- | --- |
| Cartella su questo telefono | Scegli una cartella (telefono, scheda SD o una cartella sincronizzata da un'altra app, es. Syncthing) |
| Nextcloud / WebDAV | Indirizzo del server, nome utente, una password per app (Nextcloud: Impostazioni > Sicurezza), percorso facoltativo (es. `/backups/Shopp-y`) |
| Cartella di rete (SMB) | Nome o IP del server, condivisione, percorso facoltativo (es. `/backups/Shopp-y`), nome utente, password, dominio facoltativo |
| Server SFTP | Server, porta (22), percorso facoltativo (es. `/backups/Shopp-y`), nome utente, password. L'impronta del server viene accettata la prima volta e poi verificata |

**Prova connessione** controlla una destinazione prima di fidarti. Le password sono cifrate con l'archivio sicuro del telefono e fanno parte di un backup solo se lo cripti (vedi sotto). In un backup non criptato, chi lo apre può comunque leggere l'indirizzo del server e il nome utente di una destinazione.

### Crittografia

Di norma chiunque abbia un file di backup può leggerlo. Attiva **Impostazioni > Backup > Cripta i backup** e scegli una password (almeno 8 caratteri, digitata due volte): i nuovi backup si aprono solo con quella. I loro nomi finiscono con `.zip.age`. Le password delle tue destinazioni sono allora incluse, quindi su un nuovo telefono basta questa.

**Scrivi la password in un posto sicuro.** Senza, nessuno può aprire i tuoi backup, nemmeno tu. Se la cambi, i backup più vecchi mantengono la password con cui sono stati creati. Quelli fatti prima di attivare la crittografia restano non criptati finché i più recenti non li sostituiscono.

Un backup criptato si apre anche su un computer, senza Shopp-y, con lo strumento gratuito [age](https://age-encryption.org): `age -d -o backup.zip shoppy-….zip.age`.

### Quando si fanno i backup

- **Backup giornaliero** all'ora scelta (predefinito 03:00).
- **Backup dopo le modifiche**: qualche minuto dopo un cambiamento (attivo di default).
- **Esegui backup ora** quando vuoi.
- **Backup giornalieri da conservare** (predefinito 10) e **Backup dopo le modifiche da conservare** (predefinito 5): ogni tipo è contato a parte, quindi una giornata con molte modifiche non cancella mai i backup giornalieri. I più vecchi vengono eliminati in ogni destinazione. "Esegui backup ora" conta come backup giornaliero.

Se un server non è raggiungibile, l'app riprova 3 volte in circa 2 ore. Se un backup automatico non riesce comunque, una notifica dice dove e perché; toccala per aprire i backup. Il riepilogo delle Impostazioni mostra allora "Non riuscito" con la destinazione, finché un backup lì non riesce di nuovo.

Nell'elenco di ripristino, i backup fatti dopo una modifica sono segnati "(dopo una modifica)".

Ogni backup viene verificato come farebbe un ripristino, senza cambiare nulla: tutto ciò che è nell'app deve essere nel backup, niente di più, e ogni prodotto, negozio, impostazione e foto deve essere identico. Poi l'app riprende il file da ogni destinazione: deve essere esattamente lo stesso. Se è così, la destinazione mostra "verificato ✓" accanto all'ora (anche nel riepilogo delle Impostazioni). Altrimenti il backup conta come fallito e dice cosa è diverso, es. "Verifica fallita: Prodotti: 2 mancanti".

Il campo **Destinazione** in cima a una destinazione mostra il percorso completo dove vanno i suoi backup. Ogni destinazione mostra quando sono riusciti l'ultimo backup giornaliero e l'ultimo backup dopo le modifiche, o perché l'ultimo è fallito. In una destinazione puoi spuntare quali backup automatici ci vanno: **Backup giornaliero** e/o **Backup dopo le modifiche** (entrambi attivi di default), per esempio solo i backup notturni per un server di casa irraggiungibile di giorno. **Esegui backup ora** va dove vanno i backup giornalieri (a tutte le destinazioni attive se nessuna ha il backup giornaliero spuntato).

Per le destinazioni di rete (Nextcloud, SMB, SFTP), ogni tipo spuntato ha una scelta **Connessione**: **Dati mobili, anche in roaming**, **Dati mobili, non in roaming** (predefinito) o **Solo Wi-Fi**. Per esempio i backup notturni anche in roaming, ma quelli dopo le modifiche solo senza roaming. Quando un backup è dovuto e la connessione non è consentita, quella destinazione aspetta e fa il backup da sola appena lo è, con i dati più recenti; aspetta solo il più recente. Nel frattempo la destinazione mostra «in attesa del Wi-Fi» o simile. Le cartelle locali vengono salvate subito. **Esegui backup ora** ignora queste scelte.

### Ripristinare

**Ripristina** elenca i backup trovati in una destinazione, o ti fa scegliere **Un file...** ovunque sul telefono. I backup criptati hanno un lucchetto nell'elenco; per questi l'app usa la tua password attuale o chiede quella con cui sono stati creati. Il backup viene prima controllato; poi sostituisce tutti i prodotti, negozi, categorie, unità, foto e impostazioni attuali. Le destinazioni già impostate sul dispositivo restano come sono; quelle mancanti vengono aggiunte, disattivate. Da un backup criptato tornano con la loro password: basta attivarle. Altrimenti toccane una per inserire la password; le cartelle locali vanno sempre scelte di nuovo. Su un secondo dispositivo attivale solo se deve fare il backup anche lì: i dispositivi che condividono una cartella eliminano anche i backup più vecchi degli altri. I permessi di Android non sono nel backup: se i tuoi negozi usano avvisi e su questo dispositivo manca qualcosa, Shopp-y lo dice dopo il ripristino e ti porta alla pagina giusta.

## Consigli

- **Riempi la lista a casa** dalla pagina di un negozio (**Prodotti di questo negozio**) o dalla scheda Prodotti con i pulsanti +.
- **I negozi lontani** (per esempio all'estero) restano fuori dalla vista di tutti i giorni: la lista parte da "Negozi entro xx km". Scegli **Tutti i negozi** per vederli comunque.
- **Nuovo prodotto in negozio:** scansionalo dalla scheda Lista. Shopp-y lo crea con codice a barre, dati di Open Food Facts e il negozio in cui sei.
- **Acquisto imprevisto:** scansionalo dalla scheda Lista; viene aggiunto già spuntato, con la proposta di collegarlo al negozio in cui sei.
- **Trova i prodotti incompleti** dalla riga rossa **Manca** nella scheda Prodotti, o cercandoli.
- **Nuovo telefono:** installa Shopp-y, ripristina l'ultimo backup con **Un file...**, poi riattiva le destinazioni di backup (vedi il ripristino).
- **Dopo un errore:** al prossimo avvio Shopp-y mostra cosa è andato storto. Tocca **Copia** e invia i dettagli, così il problema può essere risolto. Non viene inviato niente da solo.
