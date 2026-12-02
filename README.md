<p align="center">
  <img src="immagini/avatar.png" width="160" alt="Robottino">
</p>

<h1 align="center">Robottino</h1>
<h3 align="center">Ti fa compagnia sempre.<br>Pulisce solo quando vuoi tu.</h3>

<p align="center">Il robot aspirapolvere per il desktop di Windows.<br>
Gironzola per lo schermo e ti tiene compagnia (<b>Sheep</b>), oppure mette in ordine i file del desktop (<b>Cleaner</b>), solo quando glielo chiedi.</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Scarica l'ultima versione</b></a>
</p>

<p align="center">
  <img src="immagini/base.png" width="640" alt="La base del Robottino in modalità Sheep e Cleaner">
</p>

## Cosa fa

### 🐑 Sheep: ti tiene compagnia
- Gira per il desktop come un vero robot aspirapolvere e torna alla base a ricaricarsi.
- Tre percorsi: **casuale**, **a S** oppure **a S incrociata**. Nei percorsi a S fa prima il giro dei bordi, poi pulisce zona per zona.
- Gira attorno alle finestre aperte senza mai entrarci, e si nasconde quando guardi un video a schermo intero.
- Tipo di pulizia **Aspira** oppure **Lava**, con una scia d'acqua che si asciuga dopo 1, 2 o 4 secondi.
- Ogni tanto "aspira la polvere" dalle icone, solo per finta.
- Con le icone non attraversabili ci sbatte contro, fa un po' di retromarcia e cambia direzione, come un robot vero.
- **Non tocca mai i tuoi file:** è solo per divertimento.

### 🧹 Cleaner: mette in ordine il desktop
- **Pulisce i file del desktop:** li sposta in una cartella, divisi per tipo (documenti, immagini, video…), con l'icona che viene risucchiata come un lenzuolo.
- **Riordina le icone:** le spinge una a una nella griglia di Windows, mantenendo il loro ordine e lasciando libera la zona della base.
- **Non cancella mai niente:** *"Annulla l'ultima operazione"* rimette i file al loro posto, nello stesso punto del desktop. Ripetendolo, annulla anche le operazioni precedenti.
- Va più piano quando i file sono pochi e più veloce quando sono tanti. Con il **Turbo** fa tutto in un attimo.

### 🗓 Pulizia programmata e modalità notte
- Sceglie da solo quando fare il giro: ogni giorno, ogni tot ore, una volta a settimana oppure solo in alcuni giorni.
- Disegna la traccia del percorso, come le app dei robot veri. Se non sei al PC, la mappa resta sul desktop finché non torni (un clic sul fumetto la cancella).
- Fa parte della modalità Sheep: è uno spettacolo, i file restano dove sono. Per metterli in ordine c'è Cleaner.
- Dopo il tramonto abbassa le luci del desktop e accende il suo faro.

### 🖥🖥 Due monitor
Usa tutti gli schermi come un unico desktop: passa da uno all'altro, la pulizia programmata li copre tutti e il riordino lavora sullo schermo dove sta la base. (Gli schermi devono avere la stessa scala; altrimenti usa solo quello principale.)

### 😴 Modalità sonno
Solo in Sheep: se non usi il PC per un po', torna alla base e si addormenta: chiude gli occhi e gli escono le "z". Ogni tanto apre un occhio e si guarda intorno. Al primo movimento del mouse si sveglia.

<p align="center">
  <img src="immagini/sonno.gif" width="330" alt="Il Robottino che dorme">
</p>

### 🎄 A Natale
Dall'8 dicembre al 6 gennaio il Robottino si mette il cappello rosso, con la coda che dondola mentre gira. Sulla base la scritta ROBOTTINO si accende di lucine colorate e la pecora ha il suo cappellino. In modalità Sheep lascia dietro di sé una catena di luci che si spengono da sole dopo pochi secondi, e mai sopra le finestre su cui lavori.

### ⚙️ Impostazioni
Si aprono dalla rotellina sulla base o col tasto destro sul robottino. In cima a ogni scheda c'è la funzione **Predefinita**, quella che parte col tasto ▶; la scheda **?** spiega in breve le due modalità.

<p align="center">
  <img src="immagini/pannello.png" width="820" alt="Il pannello delle impostazioni">
</p>

## Requisiti
- Windows 10 o Windows 11.
- Nient'altro: usa PowerShell, che è già incluso in Windows. Non serve installare niente e non servono permessi di amministratore.
- Niente intelligenza artificiale e niente connessione a Internet.
- Funziona anche sui PC aziendali con antivirus.

## Come si avvia
1. Scarica lo zip dall'[ultima versione](../../releases/latest).
2. Estrai i due file (`robottino.ps1` e `Avvia Robottino.bat`) in una cartella a tua scelta.
3. Fai doppio clic su **Avvia Robottino.bat**.

La prima volta Windows potrebbe mostrare un avviso perché il file viene da Internet. In quel caso clicca *Ulteriori informazioni* e poi *Esegui comunque*.

Per farlo partire insieme a Windows, metti un collegamento ad *Avvia Robottino.bat* nella cartella Esecuzione automatica: premi `Win + R`, scrivi `shell:startup` e premi Invio.

## Come aggiornare
1. Spegni il robottino (scheda Crediti → *Spegni il robottino*).
2. Sostituisci `robottino.ps1` e `Avvia Robottino.bat` con quelli della nuova versione (oppure estrai lo zip in una cartella nuova).
3. Riavvialo con **Avvia Robottino.bat**.

I file già aspirati restano nella cartella della base e impostazioni e cronologia restano in `%LOCALAPPDATA%\Robottino`: anche dopo l'aggiornamento *"Annulla l'ultima operazione"* rimette i file al loro posto sul desktop.

## Come si usa
| Cosa fai | Cosa succede |
|---|---|
| Pecora / scopa sulla base | Scegli la modalità Sheep o Cleaner |
| ▶ sulla base | Parte (Sheep: a spasso; Cleaner: pulisce i file) |
| ■ sulla base | Si ferma e torna alla base |
| Rotellina o tasto destro sul robottino | Apre le impostazioni |
| Doppio clic sul robottino | Pausa / riparti |
| Trascini una cartella sul robottino | Ti dice cosa c'è dentro |
| Trascini la base | La sposti dove vuoi |

## Dove salva i dati
- I file raccolti dal desktop finiscono nella cartella **Base del Robottino** sul desktop (si può cambiare dalle impostazioni).
- Le impostazioni e la cronologia per annullare stanno in `%LOCALAPPDATA%\Robottino`.

**Per disinstallare** basta cancellare la cartella del programma e `%LOCALAPPDATA%\Robottino`.

## Crediti
Creato da **Claudio Franca**.

Se ti piace, puoi offrirmi un caffè ☕ su **[Ko-fi](https://ko-fi.com/claudiofranca68)**.
