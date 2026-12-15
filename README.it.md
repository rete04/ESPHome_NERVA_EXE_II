# Nerva Exe II → Home Assistant (ESP32 + ESPHome)

**Italiano** | [English](README.en.md)

Legge via Bluetooth Low Energy i dati dello scooter elettrico **Nerva Exe II** (carica della batteria, corrente, temperature, chilometri, autonomia, consumi, stato di carica e guasti) e li pubblica in **Home Assistant** usando un **ESP32** con **ESPHome**.

> Progetto indipendente, **non affiliato a Nerva**. È nato osservando il comportamento dell'app ufficiale sul proprio scooter. Vedi [Avvertenze](#avvertenze).

## Indice

- [Cosa fa](#cosa-fa)
- [Stato del progetto](#stato-del-progetto)
- [Requisiti](#requisiti)
- [Cosa ti serve prima di iniziare](#cosa-ti-serve-prima-di-iniziare)
- [Installazione](#installazione)
- [Entità in Home Assistant](#entità-in-home-assistant)
- [Entità sempre valide anche con l'ESP32 spento](#entità-sempre-valide-anche-con-lesp32-spento)
- [Come funziona](#come-funziona)
- [Formato dei dati](#formato-dei-dati)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)
- [Limitazioni](#limitazioni)
- [Sicurezza e privacy](#sicurezza-e-privacy)
- [Avvertenze](#avvertenze)
- [Contribuire](#contribuire)

## Cosa fa

- Si collega allo scooter via BLE, esegue l'abbinamento con la password Bluetooth e cifra il collegamento.
- Ogni 6 secondi manda la stessa richiesta di stato dell'app e decodifica la risposta.
- Espone in Home Assistant: carica %, stato di salute (SOH), corrente della batteria, limiti di corrente del BMS, chilometraggio, autonomia, velocità, potenza, consumi, cinque temperature, stato "in carica" e "guasto".
- Offre un interruttore per liberare la connessione quando vuoi usare l'app Nerva.

È **solo lettura**: non invia comandi allo scooter (accensione, carica, blocco).

## Stato del progetto

| Cosa | Stato |
|---|---|
| Lettura dei dati con cifratura avviata a mano (pulsante) | Verificato su Nerva Exe II |
| Cifratura automatica a ogni connessione (versione 1.5) | In prova |
| Altri modelli Nerva (EXE, Cargo, LIFT) | Non provato |
| Comandi verso lo scooter | Non implementato |

Verificato con: ESP32 (`esp32dev`), ESPHome 2026.10 e 2026.11, framework `esp-idf`.

## Requisiti

- Uno scooter **Nerva Exe II** con app Nerva funzionante.
- Una scheda **ESP32** classica (con Bluetooth LE e Wi-Fi). Non servono sensori o cablaggi.
- **Home Assistant** con l'integrazione **ESPHome** (add-on o installazione propria).
- Rete Wi-Fi a **2,4 GHz** raggiungibile dal punto in cui tieni l'ESP32.
- L'ESP32 deve stare **vicino allo scooter** (qualche metro, RSSI meglio di circa -75 dBm) **e** dove arriva il Wi-Fi.

## Cosa ti serve prima di iniziare

| Dato | Dove lo trovi |
|---|---|
| **MAC BLE dello scooter** | Con l'app *nRF Connect* (Android/iOS): scansiona e cerca un dispositivo con nome tipo `EXE2T...`; il suo indirizzo è il MAC. |
| **VIN** (17 caratteri) | Nei dati del veicolo dell'app Nerva o nella documentazione dello scooter. Lo scooter lo mostra anche nei suoi pacchetti BLE. |
| **Password Bluetooth** (6 cifre) | È il PIN che inserisci quando abbini lo scooter al telefono. Si trova nella documentazione dello scooter o presso il rivenditore. |

La **password dell'app Nerva** (8 caratteri) non serve: questo progetto non invia comandi.

## Installazione

1. **Copia i file** in una cartella di ESPHome: `nerva-exe2.yaml`, e crea `secrets.yaml` a partire da `secrets.example.yaml`.
2. **Compila `secrets.yaml`** con rete Wi-Fi, chiave API, MAC, VIN e password Bluetooth. La chiave API si genera con `openssl rand -base64 32` (oppure dalla dashboard ESPHome).
3. **Installa il firmware sull'ESP32.** La prima volta serve il cavo USB (o la pagina di flash web di ESPHome); gli aggiornamenti successivi vanno via Wi-Fi.
4. **Aggiungi il dispositivo in Home Assistant** (Impostazioni → Dispositivi e servizi → ESPHome), se non viene trovato da solo, con la chiave API.
5. **Prima prova**: chiudi l'app Nerva sul telefono, avvicina l'ESP32 allo scooter acceso o in carica e guarda i log dell'ESP32:
   - lo scooter chiede la sicurezza → compare "Lo scooter chiede la password Bluetooth: la invio";
   - compare `auth complete` / `auth success`;
   - poi righe `RX ...` e i sensori in Home Assistant si popolano.
6. **Alle connessioni successive** il firmware chiede da solo la cifratura un secondo dopo il collegamento. Se non succede, premi il pulsante **Avvia cifratura BLE** (sezione Diagnostica del dispositivo).

Per **rifare l'abbinamento da zero** usa il pulsante **Dimentica abbinamento ESP32**, poi spegni e riaccendi l'interruttore **Connessione BLE**.

## Entità in Home Assistant

| Entità | Unità | Note |
|---|---|---|
| Carica batteria | % | |
| Stato di salute batteria (SOH) | % | |
| Corrente batteria | A | Negativa in carica |
| Limite corrente di carica (BMS) | A | |
| Limite corrente di scarica (BMS) | A | |
| Chilometraggio totale | km | |
| Autonomia stimata | km | |
| Velocità | km/h | |
| Potenza motore | kW | |
| Consumo ultimi 20 km, Consumo medio | kWh | |
| Temperatura batteria, MCU, motore, VCU, veicolo | °C | |
| In carica | on/off | Derivato dalla corrente (< -1 A) |
| Guasto | on/off | Da bit di guasto del pacchetto |
| Connesso | on/off | Collegamento BLE attivo |
| Pacchetti validi | contatore | Diagnostica |
| Connessione BLE | interruttore | Spegnilo per usare l'app Nerva |
| Avvia cifratura BLE, Dimentica abbinamento ESP32 | pulsanti | Diagnostica |

## Entità sempre valide anche con l'ESP32 spento

Quando l'ESP32 è spento o fuori rete, Home Assistant segna come *non disponibili* le sue entità: il firmware non può evitarlo. Il file `nerva-ha-templates.yaml` crea entità template che restituiscono sempre un valore valido (0 per i numeri, off per gli stati).

1. Copia il contenuto sotto `template:` in `configuration.yaml` (o salvalo come package).
2. Controlla che gli ID sorgente (`sensor.nerva_exe_ii_...`) corrispondano a quelli delle tue entità e correggili se serve.
3. Ricarica i template.

Con il fallback a 0 lo storico registra 0 quando l'ESP32 è spento. Il chilometraggio totale mantiene invece l'ultimo valore noto, per non far sembrare un azzeramento del contatore.

## Come funziona

**Servizi GATT dello scooter**

| Servizio | Caratteristica | Proprietà | Uso |
|---|---|---|---|
| `0xFFF0` | `0xFFF1` | lettura, notifica | Risposte dello scooter |
| `0xFFF0` | `0xFFF2` | lettura, scrittura | Richieste |

**Sequenza**

1. L'ESP32 si collega e lo scooter richiede la sicurezza.
2. L'ESP32 risponde con la password Bluetooth (`io_capability: keyboard_only`, `auth_req_mode: bond_mitm`) e l'abbinamento viene salvato.
3. Nelle connessioni successive **lo scooter non richiede più la sicurezza e ESPHome non cifra da solo**: senza cifratura lo scooter non risponde. Per questo il firmware richiede esplicitamente la cifratura (`esp_ble_set_encryption`) un secondo dopo il collegamento, e di nuovo se per 20 secondi non arrivano dati.
4. Ogni 6 secondi scrive su `FFF2` il pacchetto di richiesta e riceve il pacchetto di stato in notifica su `FFF1`.
5. Le notifiche possono arrivare spezzate o unite: il firmware le ricostruisce cercando l'intestazione `SZHY` e usando il byte di lunghezza, e scarta i pacchetti con checksum errato.

## Formato dei dati

Tutti i pacchetti iniziano con l'ASCII `SZHY` (`53 5A 48 59`), poi tipo (1 byte), lunghezza totale (1 byte), tre byte a zero e il contenuto. L'ultimo byte è il **checksum**: somma di tutti i byte precedenti, modulo 256.

**Richiesta di stato** (30 byte, ogni 6 s):

```
53 5A 48 59 01 | 1E | 00 00 00 | 46 | VIN (17 caratteri ASCII) | 01 02 | checksum
```

`01 02` è il codice modello dell'Exe II. Dall'app risultano altri codici (`01 01` EXE, `01 03` Cargo, `01 04` LIFT), mai provati.

**Pacchetto di stato** (tipo `0x02`, 139 byte). Posizioni contate da zero dall'inizio del pacchetto, valori a più byte in little-endian:

| Byte | Contenuto | Formula |
|---|---|---|
| 10 | Temperatura MCU | valore − 40 °C |
| 11 | Temperatura motore | valore − 40 °C |
| 12 | Velocità | km/h |
| 14 | Potenza MCU | valore / 10 kW |
| 15 | Temperatura batteria | valore − 40 °C |
| 16 | Temperatura VCU | valore − 40 °C |
| 17 | Temperatura veicolo | valore − 40 °C |
| 20–21 | Limite corrente di scarica (BMS) | valore / 10 A |
| 24 | Carica batteria | % |
| 25 | SOH | % |
| 26–27 | Limite corrente di carica (BMS) | valore / 10 A |
| 28–29 | Corrente batteria | valore / 10 − 300 A (negativa in carica) |
| 30–32 | Chilometraggio totale | valore / 10 km |
| 33–34 | Autonomia | valore / 10 km |
| 35 | Consumo ultimi 20 km | valore / 10 kWh |
| 36 | Consumo medio | valore / 10 kWh |
| 37 | Bit di guasto | bit 0–6: VCU, MCU, display, DCDC, OBC, ABS, BMS |

I valori sono stati confrontati con quelli mostrati dall'app Nerva, tranne velocità, potenza e bit di guasto (verificati solo con lo scooter fermo). Il byte 18 è una seconda temperatura non identificata. I codici di guasto dettagliati sono presenti nel pacchetto ma non sono decodificati.

Lo scooter manda anche pacchetti di tipo `0x01` (31 byte) con il VIN e testo con le versioni firmware dei moduli: il firmware li riceve e li ignora.

## Risoluzione dei problemi

| Sintomo | Cosa controllare |
|---|---|
| `Connection open error, status=133` / `rsn 0x3e` | Segnale troppo debole o scooter spento: avvicina l'ESP32 (cerca `RSSI` nella riga `Found device`). |
| `auth fail reason=80` | L'abbinamento fallisce: controlla `nerva_passkey` in `secrets.yaml` e che `io_capability: keyboard_only` e `auth_req_mode: bond_mitm` siano attivi. |
| Si collega, vedi `TX` ma nessun `RX` | Cifratura non attiva: premi **Avvia cifratura BLE** e cerca `esp_ble_set_encryption -> 0` e `auth success`. Se non va, **Dimentica abbinamento ESP32** e riprova. |
| Non si collega mai | Chiudi l'app Nerva sul telefono: lo scooter probabilmente accetta una sola connessione alla volta. |
| L'ESP32 non trova il Wi-Fi | Serve una rete a 2,4 GHz; avvicinalo al router e usa un alimentatore da almeno 1 A. |
| I pulsanti non compaiono in Home Assistant | Il dispositivo deve essersi collegato con il firmware nuovo: controlla la versione nella scheda del dispositivo e ricarica l'integrazione ESPHome. |
| `Unsuccessful boot attempts` alto nel log | Troppi riavvii ravvicinati: dopo 10 l'ESP32 entra in modalità sicura. Lascialo acceso qualche minuto. |

Per vedere i dettagli della connessione imposta `logger: level: VERBOSE` e decommenta i livelli per componente nel file YAML.

## Limitazioni

- Solo lettura, nessun comando.
- Un solo client BLE alla volta: mentre l'ESP32 è collegato l'app Nerva sul telefono potrebbe non collegarsi. Usa l'interruttore **Connessione BLE**.
- L'ESP32 deve stare nel raggio del Bluetooth dello scooter e del Wi-Fi.
- Il formato dei dati è stato ricavato da osservazione e non è documentato da Nerva: un aggiornamento del firmware dello scooter potrebbe cambiarlo.
- Non è chiaro se l'abbinamento dell'ESP32 sostituisca quello del telefono: dopo la prima prova verifica che l'app Nerva si colleghi ancora.

## Sicurezza e privacy

- **Non pubblicare mai `secrets.yaml`**: contiene VIN, password Bluetooth, chiave API e Wi-Fi. Il `.gitignore` incluso lo esclude.
- Il VIN è un dato identificativo del tuo veicolo: non incollarlo in issue, log o screenshot (compare nei log `TX` all'avvio con log DEBUG).
- Gli aggiornamenti OTA sono cifrati con la chiave API e senza password separata.

## Avvertenze

- Progetto non ufficiale, **non affiliato né approvato da Nerva**. Nomi e marchi appartengono ai rispettivi proprietari.
- Usalo solo sul **tuo** veicolo e a tuo rischio: il software è fornito senza garanzie.
- Non inviare comandi allo scooter "a tentativi": la gestione della carica passa dal BMS e un comando sbagliato può avere conseguenze sulla batteria.
- I dati non sostituiscono quelli del cruscotto e non vanno usati per decisioni di sicurezza.

## Contribuire

Segnalazioni e miglioramenti sono benvenuti, in particolare: prove su altri modelli, decodifica dei codici di guasto, della velocità e della potenza in marcia, e dei comandi (solo se capiti a fondo). Quando apri una issue allega il log (senza VIN e password) e la versione di ESPHome.

## Licenza

Da scegliere (per esempio MIT). Aggiungi un file `LICENSE` prima di pubblicare.
