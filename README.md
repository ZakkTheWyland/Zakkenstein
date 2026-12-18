# Zakkenstein

**IT** · Una sola pagina web per collegare dal computer i caricatori usati nelle gare Mini 4WD: telemetria in tempo reale, programmi, sequenze, accoppiamento delle pile NiMH, archivio delle celle e contagiri dei motori dal microfono. Non serve installare nulla: si apre in Chrome o Edge e lavora in locale, senza account e senza server.

**EN** · A single web page to connect, from the computer, the chargers used in Mini 4WD races: real-time telemetry, programs, sequences, NiMH battery matching, cell archive and a motor tachometer from the microphone. Nothing to install: it opens in Chrome or Edge and works locally, with no account and no server.

![Zakkenstein](docs/screenshots/01-menu.png)

## Schermate · Screenshots

Dati simulati · Simulated data

| | |
|---|---|
| **NC3000 Octa** – slot, coppie collegate e grafico · slots, linked pairs and chart<br>![NC3000 Octa](docs/screenshots/02-octa.png) | **NC3000 Octa** – confronto degli 8 slot · 8-slot comparison<br>![Confronto slot](docs/screenshots/03-octa-confronto.png) |
| **Ultra Duo** – registro in tempo reale su due uscite · real-time log on two outputs<br>![Ultra Duo](docs/screenshots/04-ultraduo.png) | **Ultra Duo** – storico delle scariche e accoppiamento · discharge history and matching<br>![Storico Ultra Duo](docs/screenshots/05-ultraduo-storico.png) |
| **Toolkit M8D** – registri della scheda SD · SD card logs<br>![Toolkit M8D](docs/screenshots/06-m8d.png) | **English** – lingua inglese · English language<br>![English](docs/screenshots/07-menu-en.png) |
| **Giri motore** – contagiri dal microfono · tachometer from the microphone<br>![Giri motore](docs/screenshots/08-giri-motore.png) | **Giri motore** – archivio motori, laser e andamento · motor archive, laser and trend<br>![Archivio motori](docs/screenshots/09-giri-motore-archivio.png) |

## Caricatori · Chargers

| Caricatore · Charger | Collegamento · Connection | Stato · Status |
|---|---|---|
| SkyRC NC3000 Octa | Bluetooth | Disponibile · Available |
| Graupner Ultra Duo Plus 40 / 45 / 50 / 60 / 80 | USB | Disponibile · Available |
| ToolkitRC M8D | Registri SD · SD logs | Disponibile · Available |
| SkyRC NC3000 Pro | Bluetooth | In sviluppo · In development |

## Motori · Motors

**Giri motore · Motor RPM** – legge i giri dei motori Mini 4WD dal suono, con il microfono del computer o del telefono (anche iPhone, dal sito online) o da una registrazione. Ogni motore ha la sua sigla, il suo archivio con i valori del contagiri laser inseriti a mano, l'andamento nel tempo e il confronto con i limiti di gara. "Copia lista" prepara l'elenco da incollare sul telefono per le gare; i dati vanno anche in `Motori/motori.txt` e `Motori/misure.txt`, testo tabulato da aprire in Excel.

**Giri motore · Motor RPM** – reads the rpm of Mini 4WD motors from their sound, with the computer's or phone's microphone (iPhone too, from the online site) or from a recording. Each motor has its code, its archive with laser tachometer values entered by hand, its trend over time and the check against race limits. "Copy list" prepares the list to paste on the phone for races; the data also goes to `Motori/motori.txt` and `Motori/misure.txt`, tab-separated text to open in Excel.

## Come si usa · How to use

1. Scarica lo zip dell'ultima versione da **Releases** e scompattalo. · Download the latest zip from **Releases** and unzip it.
2. Apri `Zakkenstein.html` con doppio clic in Chrome o Edge. · Open `Zakkenstein.html` by double-clicking it in Chrome or Edge.
3. La prima volta scegli la cartella Zakkenstein: l'app crea una sottocartella per ogni caricatore e una per i motori. · The first time, choose the Zakkenstein folder: the app creates a subfolder for each charger and one for the motors.

Lingua italiana o inglese sotto il titolo della pagina iniziale. · Italian or English below the title of the start page.

Istruzioni complete in `LEGGIMI.txt` e nella guida "i" di ogni caricatore. · Full instructions in `LEGGIMI.txt` and in each charger's "i" guide.

## Online

Versione da aprire direttamente nel browser: https://zakkthewyland.github.io/Zakkenstein/ · Version to open directly in the browser: https://zakkthewyland.github.io/Zakkenstein/

## Licenza · License

MIT, vedi `LICENSE`. I protocolli vengono dal lavoro di progetti della community, citati in `LICENSE` e `LEGGIMI.txt`. · MIT, see `LICENSE`. The protocols come from the work of community projects, credited in `LICENSE` and `LEGGIMI.txt`.

SkyRC, Graupner e ToolkitRC sono marchi dei rispettivi proprietari; il progetto non è affiliato a loro. · SkyRC, Graupner and ToolkitRC are trademarks of their respective owners; the project is not affiliated with them.
