# Changelog

Versioni del pacchetto Tesoriere (agente, motore, console). Per ogni versione: cosa cambia e, se serve, l'ordine
dell'aggiornamento. **⚠ migrazione prima** = eseguire la migrazione del database *prima* di aggiornare il codice.

## 0.7.0 — 30/11/2026 — Classe 5 parcheggiata fuori orizzonte
- **Regola nuova** (`regole.yaml` 0.7.0, sezione `parcheggio_fuori_orizzonte`, classi `[5]`, `giorni_dopo_orizzonte: 7`):
  i fornitori di classe 5 non si pagano mai nell'orizzonte, anche con cassa disponibile.
  - Scadenza nell'orizzonte (anche scaduta) → primo giorno lavorativo da fine orizzonte + 7 giorni, regola
    `parcheggio_fuori_orizzonte`: rientrano nell'orizzonte una volta a settimana e si spostano tutte insieme.
  - Scadenza già oltre l'orizzonte → invariata (`fuori_orizzonte`).
  - Note di credito: seguono il pagamento del fornitore (quindi anche loro oltre l'orizzonte).
  - Slittamento massimo, scaduto massimo e pagamento minimo dell'anagrafica non si applicano alla classe 5.
  - Precedenza invariata: BLOC, regole automatiche e accordi vengono prima della classe da anagrafica.
- **Fabbisogno**: le scadenze parcheggiate fuori orizzonte non pesano sul fabbisogno; il foglio Fabbisogno e il JSON
  (`fabbisogno.fuori_orizzonte_n/_importo/_data`) le mostrano a parte. *Riepilogo_fornitori* non le conta nell'orizzonte.
- **Console ed export per conto**: "Parcheggiato" comprende la classe 5 fuori orizzonte; "Nell'orizzonte" la esclude.
- Verifica (Report e anagrafica del 30/11, con la 0.6.3): 532 scadenze di classe 5 per 4.114.236,49 € parcheggiate al
  04/02/2027; prima 1.637.484,78 € di classe 5 si pagavano nell'orizzonte (slittate) e 2.476.751,50 € erano parcheggiate
  a fine orizzonte. Classi 0–4 invariate. Picco di fabbisogno da 2.334.005,80 € a 180.475,32 € (01/01/2027); restano
  la quota classe 0 (68.272,77 €) e classe 1 (112.202,55 €). Verifica degli accordi invariata (oltre il fido dal 09/12).
- Nessuna migrazione del database (la regola è un valore di testo in `tes_proposta_riga.regola`).

## 0.6.3 — 30/11/2026 — Report di cassa 2026-27
Il Report ha una riga di incasso in più e i fornitori della previsione divisi per conto (righe Farmaco e
Parafarmaco, Locazioni, Vari) invece che per modalità (RID, RIBA, Bonifico, rimaste vuote).
- `fonti_dati.yaml` (versione 0.2.0): entrata "Incassi POS - Unicredit (causale IP)"; nuovo elenco `righe.fornitori`
  con tutte le righe fornitori del totale uscite, usato solo dal controllo `cache_coerente`.
- `carica.py`: il controllo somma l'elenco `fornitori` (un'etichetta assente si salta) più lo Scaduto; vale anche
  la vecchia forma con `fornitori_rid/riba/bo`.
- Effetto delle righe per conto: nessuno sui numeri (il motore ricalcola i fornitori dallo scadenzario); sparisce
  il falso avviso di `cache_coerente`.
- **"Pagamenti anticipati per acquisti merce"** (la ex riga "Fornitori RID", rinominata nel Report): previsioni di
  pagamenti anticipati inserite a mano, ora lette come uscita fissa alla loro data (come le righe a budget, mai spostate).
  Prima il motore le ignorava: sul Report del 30/11 un'uscita di 400.000 € il 01/12 non entrava nel piano.
  Verifica (Report e anagrafica del 30/11): scoperto del piano da regole da 298.741,26 € a 698.741,26 €; tagli da 40
  (324.803,30 €) a 52 (493.022,28 €); classe 0 e accordi oltre il fido dal 09/12 (prima mai), scoperto massimo
  205.718,98 € il 01/01/2027, 9 giorni.
  **Il Report va rinominato** prima di aggiornare il pacchetto: senza quella riga il run si ferma con errore.
- Il motore continua a includere le scadenze dei fornitori su conti diversi dai tre (es. Debiti vs Enti Tributari),
  che il Report non conta nelle righe per conto (deciso 30/11).
- Un Report precedente (senza la riga Unicredit) non si legge più con questa configurazione.
- Nessuna migrazione del database.

## 0.6.2 — 10/11/2026 — Ambiente stabile e skill unica
Contesto: dopo una ricostruzione del container il venv si è rotto (puntava al Python dell'immagine, cambiato da
3.14.7 a 3.14.9) e l'agente seguiva una copia della skill riscritta dal curator di Hermes con percorsi `/data` inesistenti.
- **`prepara_ambiente.sh`**: copia del Python standalone nel volume (`.python`), venv, librerie, verifica di config,
  cartelle e database. La skill lo esegue prima di ogni run: con un KO l'agente si ferma (niente Python di sistema).
  Legge sempre `/opt/data/profiles/tesoriere/.env` (non `HERMES_HOME`, che nel container punta altrove).
- **Skill** arricchita con quanto appreso in esercizio: Report passato con `--input` esplicito, `.env` caricato prima
  dei comandi DB, percorsi assoluti, decisione da `esito` del JSON, `orizzonte_coperto` non aggirabile, simulazioni
  fino a una data e di un apporto di cassa, consultazione dei saldi, export per conto. Solo percorsi `/opt/data/...`.
- **`export_fornitori_conto.py`** nel pacchetto, con le stesse definizioni della pagina Fornitori della console
  (tagliato = solo tagliate; conto prevalente per importo; anagrafica in vigore).
- **SOUL**: solo `/opt/data/tesoriere` e `/opt/data/tesoreria`; niente Docker; ambiente KO = niente run; la skill non
  si modifica né si copia nel profilo.
- Documentazione: volume Docker `hermes_hermes-data`, aggiornamento con clone su Windows + `docker cp`, curator.
- Nessuna migrazione del database. Dopo l'aggiornamento: `prepara_ambiente.sh --installa`, ricopiare la SOUL nel
  profilo, togliere la copia `skills/finance/riscadenziamento-pagamenti` dal profilo, disattivare il curator.

## 0.6.1 — 31/10/2026
- Decisione: ordine di priorità 1) classe 0 · 2) accordi · 3) classe 1. Se anche tagliando tutta la classe 1 la cassa non
  basta, gli accordi non si tagliano e lo scoperto resta visibile nel suo giorno. Nessuna modifica al codice.
- Aggiunti `CLAUDE.md`, `CHANGELOG.md`, `.gitignore`: il progetto passa su repository Git.

## 0.6.0 — 29/10/2026 — Console Tesoreria
- **Console web** (`console/`, `CONSOLE.md`): cruscotto, fornitori, accordi, simulazioni, registro. Login con le utenze
  del gestionale limitato a `CONSOLE_UTENTI`; modifiche con anteprima, motivo, storico e audit.
- Fornitori: conto prevalente, debito totale, scaduto, filtro per conto; fornitori dello scadenzario non in anagrafica
  mostrati in coda e aggiungibili.
- **Il corrente degli accordi non si taglia** (`taglio.accordi: false`); nuova verifica "classe 0 e accordi onorati,
  dopo i tagli" (Excel, JSON, console, messaggio dell'agente).
- Motore: `--autore` sul run, override `stato_accordo:<cod>=…` per le simulazioni, conto contabile salvato su ogni riga.
- Database: `migrazione_2026-10-29.sql` (`tes_run.avviato_da`), **⚠ migrazione prima** `migrazione_2026-10-29_conto.sql`
  (`tes_proposta_riga.conto`); nuovo utente `tesoreria_console` (`console/docker/permessi.sql`).

## 0.5.0 — 28/10/2026 — Due fasi, Telegram, anagrafica su Postgres
- **Piano in due fasi**: piano da regole + piano di taglio per rilevanza (`piano.modalita: due_fasi`, `taglio`).
  Nuova colonna `rilevanza` (1 strategico · 2 normale · 3 sacrificabile).
- **Report via allegato Telegram** (`previsione.modalita: allegato`), archivio dei Report con impronta, avviso se arriva
  due volte lo stesso file; proposta restituita in allegato.
- **Anagrafica e accordi su Postgres** come fonte unica, a versioni con audit; `anagrafica.py` (anteprima → conferma).
  Database: `migrazione_2026-10-28.sql`.
- Installazione su Hermes in Docker (`INSTALL.md`, comandi PowerShell, `TESORIERE_HOME`).
- Correzioni: Numdoc vuoto quando il protocollo era intero numpy; Numdoc = numero documento quando il protocollo è 0.

## 0.4.0 — 27/10/2026
- Tutela compatibile con la cassa (poi assorbita dalle due fasi).
- Note di credito incluse nel tracciato di import.

## 0.3.0 — 26/10/2026
- Accordi con i fornitori (scaduto congelato, corrente protetto; stati Attivo / Proposta / Rifiutato).
- Scadenze bloccate `BLOC`, protocollo della scadenza come chiave di import, nota compatta (varchar 240),
  codici di origine della classe nella nota, scaduto congelato al 31/01/2027.
- Look-ahead 60 giorni, allerta con soglia di margine 100.000 €.

## 0.2.0 — 25/10/2026
- Niente pagamenti parziali (rate intere), classe 1 alla scadenza corrente, parcheggio a fine orizzonte.

## 0.1.0 — 24/10/2026
- Primo motore deterministico, configurazione, schema del database, SOUL e skill dell'agente.
