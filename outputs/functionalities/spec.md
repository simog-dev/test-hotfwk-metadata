# Specifiche funzionali — Prestito attrezzature

Riferimenti: **RF-xxx**, **RNF-xxx**, **A-xx**, **V-xx** rimandano al documento dei requisiti; **BR-xx** alle regole di business (§5); **PA-xx** ai punti da confermare (§6).

---

## 1. Architettura funzionale

### 1.1 Vista d'insieme

```mermaid
flowchart TB
    Admin([Amministratore]) -->|browser, HTTP/HTTPS| UI

    subgraph Container["Container unico (Docker Compose)"]
        UI["UI statica<br/>HTML + CSS + JS senza framework"]
        subgraph Backend["Backend FastAPI (Python 3.12)"]
            SEC["Sicurezza<br/>sessione, CSRF, rate limit"]
            API["Router API /api"]
            SRV["Servizi di dominio"]
            ALN["Allineamento riserve"]
            CLK["Clock (data corrente, fuso)"]
            REPO["Accesso dati (SQLAlchemy)"]
        end
        UI --> SEC --> API --> SRV
        SRV --> ALN
        SRV --> CLK
        ALN --> CLK
        SRV --> REPO
        ALN --> REPO
    end

    REPO --> DB[("SQLite su volume esterno")]
```

### 1.2 Componenti e responsabilità

| Componente | Responsabilità | Requisiti |
|---|---|---|
| UI | Pagine in italiano; chiama solo le API; mostra i dati come testo (mai `innerHTML` con dati); invia il token CSRF | RF-001–015, RNF-007, 015, 016 |
| Sicurezza | Login/logout, sessioni lato server, scadenza, CSRF, limite dei tentativi, protezione di pagine e API | RF-001, 002, RNF-004–006, 008 |
| Router API | Validazione sintattica (Pydantic), mappatura errori di dominio → HTTP | tutti |
| Servizio Catalogo | Attrezzature, copie, periodi di servizio | RF-003, 004 |
| Servizio Importazione | Parsing, validazione completa e inserimento atomico del CSV | RF-005 |
| Servizio Persone | Anagrafica, scheda, idoneità | RF-006, 007 |
| Servizio Prestiti | Prestito, rinnovo, restituzione, blocco | RF-008–010 |
| Servizio Prenotazioni | Coda, annullamento, riserva delle copie libere | RF-011, 012 |
| Allineamento riserve | Fa scadere le riserve oltre termine e scorre la coda con date teoriche | RF-012 |
| Servizio Report | Disponibilità, prestiti attivi e scaduti, utilizzo | RF-013–015 |
| Clock | Unica fonte di "oggi" e "adesso"; sostituibile nei test | RNF-014, 019 |
| Accesso dati | ORM, transazioni, vincoli | RNF-007, 009, 010 |

### 1.3 Regole architetturali

- **Transazioni**: ogni richiesta che accede ai dati di dominio apre una transazione `BEGIN IMMEDIATE` (un solo scrittore alla volta), esegue l'allineamento riserve, verifica le precondizioni, applica le modifiche e fa commit. In caso di rifiuto dell'operazione si annullano le sue modifiche, mentre l'allineamento già eseguito resta valido (savepoint o transazione separata precedente). Questo vale anche per le `GET`.
- **Stato derivato**: lo stato di una copia e l'idoneità di una persona non sono memorizzati; si calcolano dai dati (§3.3).
- **Processo**: un solo worker applicativo. Sessioni e contatore dei login falliti risiedono in memoria, quindi un riavvio chiude le sessioni.
- **Nessuno scheduler**: la correttezza non dipende da job in background (BR-20).
- La documentazione automatica di FastAPI (`/docs`, `/redoc`, `/openapi.json`) è disabilitata.

### 1.4 Pagine UI

| Path | Contenuto |
|---|---|
| `/login` | Accesso (unica pagina pubblica) |
| `/` | Disponibilità per attrezzatura (RF-013) |
| `/attrezzature`, `/attrezzature/{id}` | Catalogo; dettaglio con copie e coda; prenotazione |
| `/importa` | Importazione CSV con elenco errori |
| `/persone`, `/persone/{id}` | Anagrafica; scheda persona |
| `/prestiti` | Nuovo prestito, prestiti attivi, rinnovo, restituzione |
| `/scaduti` | Prestiti scaduti |
| `/riserve` | Riserve in corso |
| `/report` | Utilizzo nel periodo |

Ogni pagina protetta ha il pulsante di logout.

### 1.5 Configurazione

| Variabile | Obbligatoria | Default | Note |
|---|---|---|---|
| `ADMIN_USERNAME` / `ADMIN_USERNAME_FILE` | sì | — | Se manca o è vuota l'avvio fallisce con messaggio esplicito |
| `ADMIN_PASSWORD` / `ADMIN_PASSWORD_FILE` | sì | — | Trasformata in hash Argon2id in memoria all'avvio; mai scritta su disco o log |
| `APP_TIMEZONE` | no | `Europe/Rome` | Nome IANA; valore non valido → avvio fallito |
| `COOKIE_SECURE` | no | `false` | Abilita l'attributo `Secure` |
| `SESSION_IDLE_MINUTES` | no | `30` | PA-01 |
| `SESSION_MAX_HOURS` | no | `8` | PA-01 |
| `DATABASE_PATH` | no | `/data/app.db` | Su volume esterno |

---

## 2. Endpoint API

### 2.1 Convenzioni

- Base path `/api`. Corpo e risposte in JSON UTF-8 (l'importazione usa `multipart/form-data`).
- Date `YYYY-MM-DD` nel fuso dell'applicazione; istanti ISO 8601 con offset.
- Identificativi interi positivi.
- Le stringhe in ingresso sono private degli spazi iniziali e finali prima della validazione. I campi non previsti sono rifiutati (422).
- Elenchi paginati: query `page` (intero ≥ 1, default 1) e `page_size` (1–200, default 50); risposta `{"items": [...], "page": 1, "page_size": 50, "total": 0}`.

**Formato di errore**

```json
{
  "error": {
    "code": "PERSONA_NON_IDONEA",
    "message": "La persona non può ricevere nuovi prestiti.",
    "details": [{"motivo": "BLOCCATA", "fino_al": "2026-12-27"}]
  }
}
```

`message` è in italiano; `details` è presente solo quando utile.

**Errori comuni** (indicati negli endpoint con le sigle):

| Sigla | HTTP | Codice | Condizione |
|---|---|---|---|
| **S** | 401 | `NON_AUTENTICATO` | Sessione assente, scaduta o invalidata |
| **C** | 403 | `CSRF_NON_VALIDO` | Header `X-CSRF-Token` assente o errato |
| **V** | 422 | `VALIDAZIONE` | Tipo, formato o vincolo di campo, query o path non valido; `details: [{"campo": "...", "motivo": "..."}]` |
| — | 500 | `ERRORE_INTERNO` | Errore inatteso; transazione annullata, nessun dettaglio tecnico esposto |
| — | 503 | `DATABASE_OCCUPATO` | Lock non ottenuto entro 5 s |

**Intestazioni delle richieste**: tutte le richieste protette inviano il cookie `session`; `POST`, `PUT` e `DELETE` inviano anche `X-CSRF-Token`. Negli esempi sono omesse dopo il §2.2.

### 2.2 Autenticazione

#### POST /api/auth/login
Unico endpoint pubblico (RF-001). Non richiede CSRF; accetta solo `application/json`.

| Campo | Tipo | Validazione |
|---|---|---|
| `username` | string | obbligatorio, 1–100 |
| `password` | string | obbligatorio, 1–200, non privata degli spazi |

```http
POST /api/auth/login
Content-Type: application/json

{"username": "admin", "password": "una-password-lunga"}
```
```http
200 OK
Set-Cookie: session=Xy7...; HttpOnly; SameSite=Strict; Path=/

{"username": "admin", "csrf_token": "9f2c1a..."}
```

Errori:
- 401 `CREDENZIALI_NON_VALIDE` — messaggio "Username o password non validi", identico per i due casi;
- 415 `TIPO_NON_SUPPORTATO`;
- 429 `TROPPI_TENTATIVI` con header `Retry-After` (BR-02);
- V.

#### POST /api/auth/logout
Invalida la sessione (RF-002).

```http
POST /api/auth/logout
Cookie: session=Xy7...
X-CSRF-Token: 9f2c1a...
```
```http
204 No Content
Set-Cookie: session=; Max-Age=0; Path=/
```
Errori: S, C.

#### GET /api/auth/session
Restituisce la sessione corrente e il token CSRF (usato dalla UI al caricamento della pagina).

```http
GET /api/auth/session
Cookie: session=Xy7...
```
```json
{"username": "admin", "csrf_token": "9f2c1a...", "oggi": "2026-12-24"}
```
Errori: S.

### 2.3 Attrezzature

Validazioni dei campi (limiti di lunghezza: PA-05):

| Campo | Tipo | Validazione |
|---|---|---|
| `codice` | string | obbligatorio, 1–50, univoco senza distinzione maiuscole/minuscole (PA-04) |
| `nome` | string | obbligatorio, 1–200 |
| `descrizione` | string \| null | facoltativa, ≤ 2000; vuota = `null` |

#### GET /api/attrezzature
Elenco, ricerca e disponibilità (RF-003, RF-013). Query: `q` (string, ≤ 200, sottostringa di codice o nome), `page`, `page_size`. Ordine: nome, codice.

```http
GET /api/attrezzature?q=proiet&page=1
```
```json
{
  "items": [
    {
      "id": 7, "codice": "PRJ-01", "nome": "Proiettore",
      "descrizione": "Full HD, HDMI",
      "copie": {"in_servizio": 3, "disponibili": 0, "in_prestito": 2, "riservate": 1},
      "in_attesa": 2
    }
  ],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

#### POST /api/attrezzature
```http
POST /api/attrezzature

{"codice": "PRJ-01", "nome": "Proiettore", "descrizione": "Full HD, HDMI"}
```
```http
201 Created
Location: /api/attrezzature/7

{"id": 7, "codice": "PRJ-01", "nome": "Proiettore", "descrizione": "Full HD, HDMI"}
```
Errori: S, C, V; 409 `CODICE_DUPLICATO`.

#### GET /api/attrezzature/{id}
Dettaglio con copie e coda (RF-013). `persona` e `scadenza` sono valorizzati solo per copie in prestito (scadenza del prestito) o riservate (ultimo giorno utile).

```http
GET /api/attrezzature/7
```
```json
{
  "id": 7, "codice": "PRJ-01", "nome": "Proiettore", "descrizione": "Full HD, HDMI",
  "conteggi": {"in_servizio": 3, "disponibili": 0, "in_prestito": 2, "riservate": 1, "in_attesa": 1},
  "copie": [
    {"id": 31, "codice_inventario": "INV-0031", "stato": "IN_PRESTITO",
     "persona": {"id": 4, "nome": "Anna", "cognome": "Verdi"}, "scadenza": "2027-01-07",
     "prestito_id": 120, "eliminabile": false},
    {"id": 32, "codice_inventario": "INV-0032", "stato": "RISERVATA",
     "persona": {"id": 9, "nome": "Luca", "cognome": "Neri"}, "scadenza": "2026-12-26",
     "prestito_id": null, "eliminabile": false},
    {"id": 33, "codice_inventario": "INV-0033", "stato": "IN_PRESTITO",
     "persona": {"id": 11, "nome": "Sara", "cognome": "Galli"}, "scadenza": "2026-12-21",
     "prestito_id": 98, "eliminabile": false}
  ],
  "coda": [
    {"prenotazione_id": 55, "posizione": 1,
     "persona": {"id": 12, "nome": "Paolo", "cognome": "Riva"},
     "creata_il": "2026-12-22T10:15:00+01:00"}
  ]
}
```
Errori: S, V; 404 `ATTREZZATURA_NON_TROVATA`.

#### PUT /api/attrezzature/{id}
Sostituisce tutti i dati anagrafici.

```http
PUT /api/attrezzature/7

{"codice": "PRJ-01", "nome": "Videoproiettore", "descrizione": null}
```
```json
{"id": 7, "codice": "PRJ-01", "nome": "Videoproiettore", "descrizione": null}
```
Errori: S, C, V; 404 `ATTREZZATURA_NON_TROVATA`; 409 `CODICE_DUPLICATO`.

#### DELETE /api/attrezzature/{id}
```http
DELETE /api/attrezzature/8
```
```http
204 No Content
```
Errori: S, C, V; 404 `ATTREZZATURA_NON_TROVATA`; 409 `ATTREZZATURA_NON_ELIMINABILE` (`details`: `HA_COPIE`, `HA_PRESTITI`, `HA_PRENOTAZIONI`).

### 2.4 Copie

`codice_inventario`: string obbligatoria, 1–50, univoca in tutto il catalogo senza distinzione maiuscole/minuscole.

Stati: `DISPONIBILE`, `IN_PRESTITO`, `RISERVATA`, `FUORI_SERVIZIO`.

#### POST /api/attrezzature/{id}/copie
Aggiunge una copia; se esiste una coda è subito riservata (RF-004).

```http
POST /api/attrezzature/7/copie

{"codice_inventario": "INV-0034"}
```
```http
201 Created

{
  "id": 34, "attrezzatura_id": 7, "codice_inventario": "INV-0034",
  "stato": "RISERVATA",
  "riserva": {"prenotazione_id": 55, "persona_id": 12, "ultimo_giorno": "2026-12-26"}
}
```
Errori: S, C, V; 404 `ATTREZZATURA_NON_TROVATA`; 409 `CODICE_INVENTARIO_DUPLICATO`.

#### GET /api/copie
Ricerca delle copie, per la registrazione dei prestiti. Query: `q` (string, sottostringa di codice inventario, codice o nome attrezzatura), `attrezzatura_id` (int), `stato` (enum), `page`, `page_size`.

```http
GET /api/copie?q=INV-0040&stato=DISPONIBILE
```
```json
{
  "items": [{"id": 40, "codice_inventario": "INV-0040", "stato": "DISPONIBILE",
             "attrezzatura": {"id": 8, "codice": "CAM-01", "nome": "Fotocamera"}}],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

#### POST /api/copie/{id}/fuori-servizio
Nessun corpo. Vietato per copie in prestito. Se la copia è riservata si applica BR-22.

```http
POST /api/copie/32/fuori-servizio
```
```json
{
  "id": 32, "codice_inventario": "INV-0032", "stato": "FUORI_SERVIZIO",
  "effetto_prenotazione": {
    "prenotazione_id": 55, "esito": "TORNATA_IN_ATTESA", "nuova_copia_id": null
  }
}
```
`effetto_prenotazione` è `null` se la copia non era riservata; `esito` vale `RIASSEGNATA` o `TORNATA_IN_ATTESA`.

Errori: S, C, V; 404 `COPIA_NON_TROVATA`; 409 `COPIA_IN_PRESTITO`, `COPIA_GIA_FUORI_SERVIZIO`.

#### POST /api/copie/{id}/riattiva
Nessun corpo.

```http
POST /api/copie/32/riattiva
```
```json
{"id": 32, "codice_inventario": "INV-0032", "stato": "DISPONIBILE", "riserva": null}
```
Errori: S, C, V; 404 `COPIA_NON_TROVATA`; 409 `COPIA_GIA_IN_SERVIZIO`.

#### DELETE /api/copie/{id}
```http
DELETE /api/copie/41
```
```http
204 No Content
```
Errori: S, C, V; 404 `COPIA_NON_TROVATA`; 409 `COPIA_NON_ELIMINABILE` (ha prestiti o riserve, anche passati).

### 2.5 Importazione

#### POST /api/importazioni/catalogo
`multipart/form-data` con campo `file` (obbligatorio, ≤ 5 MB, ≤ 5.000 righe di dati). Formato e regole: RF-005, BR-30–BR-33.

```http
POST /api/importazioni/catalogo
Content-Type: multipart/form-data; boundary=XYZ

--XYZ
Content-Disposition: form-data; name="file"; filename="catalogo.csv"
Content-Type: text/csv

codice_attrezzatura,nome,descrizione,codice_inventario
TAB-01,Tablet,"Schermo 10"", Wi-Fi",INV-0100
TAB-01,Tablet,"Schermo 10"", Wi-Fi",INV-0101
--XYZ--
```
```json
{"attrezzature_create": 1, "copie_create": 2, "riserve_assegnate": 0}
```

Errore di contenuto (nessun dato importato):
```http
422 Unprocessable Entity

{
  "error": {
    "code": "CSV_NON_VALIDO",
    "message": "Importazione annullata: il file contiene errori.",
    "details": [
      {"riga": 3, "campo": "codice_inventario", "motivo": "Codice inventario ripetuto nel file (riga 2)"},
      {"riga": 4, "campo": "nome", "motivo": "Campo obbligatorio mancante"}
    ]
  }
}
```
Errori: S, C; 413 `FILE_TROPPO_GRANDE`; 415 `TIPO_NON_SUPPORTATO` (richiesta non multipart); 422 `VALIDAZIONE` (campo `file` mancante), `CSV_NON_VALIDO` (codifica, intestazione, righe, limite di righe).

### 2.6 Persone

| Campo | Tipo | Validazione |
|---|---|---|
| `nome` | string | obbligatorio, 1–100 |
| `cognome` | string | obbligatorio, 1–100 |
| `email` | string | obbligatoria, ≤ 254, formato email, univoca senza distinzione maiuscole/minuscole |

#### GET /api/persone
Query: `q` (sottostringa di nome, cognome, "nome cognome" o email), `attiva` (bool, facoltativo), `page`, `page_size`. Ordine: cognome, nome.

```http
GET /api/persone?q=verdi&attiva=true
```
```json
{
  "items": [{"id": 4, "nome": "Anna", "cognome": "Verdi", "email": "anna.verdi@example.org", "attiva": true}],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

#### POST /api/persone
```http
POST /api/persone

{"nome": "Anna", "cognome": "Verdi", "email": "anna.verdi@example.org"}
```
```http
201 Created
Location: /api/persone/4

{"id": 4, "nome": "Anna", "cognome": "Verdi", "email": "anna.verdi@example.org", "attiva": true}
```
Errori: S, C, V; 409 `EMAIL_DUPLICATA`.

#### GET /api/persone/{id}
Scheda della persona (RF-007). Lo storico completo è paginato su `/api/persone/{id}/prestiti`.

```http
GET /api/persone/11
```
```json
{
  "id": 11, "nome": "Sara", "cognome": "Galli", "email": "sara.galli@example.org", "attiva": true,
  "idoneita": {
    "idonea": false,
    "motivi": [{"motivo": "PRESTITO_SCADUTO"}, {"motivo": "BLOCCATA", "fino_al": "2026-12-29"}]
  },
  "prestiti_attivi": [
    {"id": 98, "attrezzatura": "Proiettore", "codice_inventario": "INV-0033",
     "data_inizio": "2026-12-07", "scadenza": "2026-12-21", "rinnovato": false,
     "scaduto": true, "giorni_ritardo": 3}
  ],
  "prenotazioni_aperte": [
    {"id": 60, "attrezzatura": "Fotocamera", "stato": "IN_ATTESA", "posizione": 2, "ultimo_giorno": null}
  ]
}
```
Errori: S, V; 404 `PERSONA_NON_TROVATA`.

#### GET /api/persone/{id}/prestiti
Storico dei prestiti restituiti, dal più recente. Query: `page`, `page_size`.

```http
GET /api/persone/11/prestiti?page=1
```
```json
{
  "items": [
    {"id": 80, "attrezzatura": "Tablet", "codice_inventario": "INV-0100",
     "data_inizio": "2026-11-25", "scadenza": "2026-12-09", "data_restituzione": "2026-12-19",
     "rinnovato": false, "giorni_ritardo": 10, "esito": "REGOLARE"}
  ],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V; 404 `PERSONA_NON_TROVATA`.

#### PUT /api/persone/{id}
```http
PUT /api/persone/4

{"nome": "Anna", "cognome": "Verdi Sala", "email": "anna.verdi@example.org"}
```
```json
{"id": 4, "nome": "Anna", "cognome": "Verdi Sala", "email": "anna.verdi@example.org", "attiva": true}
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`; 409 `EMAIL_DUPLICATA`.

#### POST /api/persone/{id}/disattiva
Nessun corpo. Annulla le prenotazioni aperte (BR-06).

```http
POST /api/persone/9/disattiva
```
```json
{"id": 9, "attiva": false, "prenotazioni_annullate": [52]}
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`; 409 `PERSONA_CON_PRESTITI_ATTIVI`, `PERSONA_GIA_DISATTIVATA`.

#### POST /api/persone/{id}/riattiva
Nessun corpo. Le prenotazioni annullate non sono ripristinate; un eventuale blocco non ancora terminato resta valido.

```http
POST /api/persone/9/riattiva
```
```json
{"id": 9, "attiva": true}
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`; 409 `PERSONA_GIA_ATTIVA`.

#### DELETE /api/persone/{id}
```http
DELETE /api/persone/15
```
```http
204 No Content
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`; 409 `PERSONA_NON_ELIMINABILE` (ha prestiti o prenotazioni, anche passati).

### 2.7 Prestiti

#### POST /api/prestiti
Registra un prestito (RF-008). Le date sono calcolate dal server e non sono accettate in input.

| Campo | Tipo | Validazione |
|---|---|---|
| `persona_id` | int | obbligatorio, > 0 |
| `copia_id` | int | obbligatorio, > 0 |

```http
POST /api/prestiti

{"persona_id": 4, "copia_id": 31}
```
```http
201 Created

{
  "id": 120, "persona_id": 4, "copia_id": 31,
  "data_inizio": "2026-12-24", "scadenza": "2027-01-07", "rinnovato": false,
  "prenotazione_evasa_id": null
}
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`, `COPIA_NON_TROVATA`; 409:
- `PERSONA_NON_IDONEA` — `details` elenca tutti i motivi: `DISATTIVATA`, `LIMITE_RAGGIUNTO`, `PRESTITO_SCADUTO`, `BLOCCATA`;
- `COPIA_NON_DISPONIBILE` — `details`: `IN_PRESTITO`, `FUORI_SERVIZIO` o `RISERVATA_AD_ALTRI`.

#### GET /api/prestiti
Prestiti attivi (RF-013). Query: `q` (sottostringa di persona, attrezzatura o codice inventario), `page`, `page_size`. Ordine: scadenza crescente.

```http
GET /api/prestiti?q=verdi
```
```json
{
  "items": [
    {"id": 120, "persona": {"id": 4, "nome": "Anna", "cognome": "Verdi"},
     "attrezzatura": {"id": 7, "nome": "Proiettore"}, "codice_inventario": "INV-0031",
     "data_inizio": "2026-12-24", "scadenza": "2027-01-07",
     "rinnovato": false, "scaduto": false, "rinnovabile": false, "motivo_non_rinnovabile": "PRENOTAZIONI_APERTE"}
  ],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

#### GET /api/prestiti/scaduti
RF-014. Query: `page`, `page_size`. Ordine: `giorni_ritardo` decrescente, poi cognome e nome.

```http
GET /api/prestiti/scaduti
```
```json
{
  "items": [
    {"id": 98, "persona": {"id": 11, "nome": "Sara", "cognome": "Galli", "email": "sara.galli@example.org"},
     "attrezzatura": "Proiettore", "codice_inventario": "INV-0033",
     "scadenza": "2026-12-21", "giorni_ritardo": 3}
  ],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

#### POST /api/prestiti/{id}/rinnovo
Nessun corpo (RF-009).

```http
POST /api/prestiti/121/rinnovo
```
```json
{"id": 121, "scadenza_precedente": "2026-12-24", "scadenza": "2026-12-31", "rinnovato": true}
```
Errori: S, C, V; 404 `PRESTITO_NON_TROVATO`; 409 `PRESTITO_NON_ATTIVO`, `GIA_RINNOVATO`, `PRESTITO_SCADUTO`, `PRENOTAZIONI_APERTE`.

#### POST /api/prestiti/{id}/restituzione
RF-010. La data è sempre quella odierna.

| Campo | Tipo | Validazione |
|---|---|---|
| `esito` | enum | facoltativo: `REGOLARE` (default), `SMARRITA`, `DANNEGGIATA` |

```http
POST /api/prestiti/98/restituzione

{"esito": "REGOLARE"}
```
```json
{
  "id": 98, "data_restituzione": "2026-12-24", "esito": "REGOLARE",
  "giorni_ritardo": 3, "bloccata_fino_al": "2026-12-29",
  "copia": {"id": 33, "stato": "RISERVATA"},
  "riserva": {"prenotazione_id": 55, "persona_id": 12, "ultimo_giorno": "2026-12-26"}
}
```
`bloccata_fino_al` è la data di blocco effettiva della persona (BR-13), qui quella di un ritardo precedente che termina più tardi; è `null` se la persona non è bloccata.

Errori: S, C, V; 404 `PRESTITO_NON_TROVATO`; 409 `PRESTITO_NON_ATTIVO`.

### 2.8 Prenotazioni e riserve

#### POST /api/prenotazioni
RF-011.

| Campo | Tipo | Validazione |
|---|---|---|
| `persona_id` | int | obbligatorio, > 0 |
| `attrezzatura_id` | int | obbligatorio, > 0 |

```http
POST /api/prenotazioni

{"persona_id": 12, "attrezzatura_id": 7}
```
```http
201 Created

{"id": 55, "persona_id": 12, "attrezzatura_id": 7, "stato": "IN_ATTESA",
 "posizione": 1, "creata_il": "2026-12-24T10:15:00+01:00"}
```
Errori: S, C, V; 404 `PERSONA_NON_TROVATA`, `ATTREZZATURA_NON_TROVATA`; 409 `PERSONA_DISATTIVATA`, `NESSUNA_COPIA_IN_SERVIZIO`, `COPIE_DISPONIBILI`, `PRENOTAZIONE_GIA_APERTA`, `PRESTITO_GIA_ATTIVO`.

#### POST /api/prenotazioni/{id}/annulla
Nessun corpo. Ammesso solo per prenotazioni aperte.

```http
POST /api/prenotazioni/55/annulla
```
```json
{
  "id": 55, "stato": "ANNULLATA",
  "riserva_successiva": {"prenotazione_id": 57, "persona_id": 14, "copia_id": 32, "ultimo_giorno": "2026-12-26"}
}
```
`riserva_successiva` è `null` se non c'era una copia riservata o se la coda è vuota.

Errori: S, C, V; 404 `PRENOTAZIONE_NON_TROVATA`; 409 `PRENOTAZIONE_NON_APERTA` (anche se appena scaduta per allineamento).

#### GET /api/riserve
Riserve in corso (RF-013), ordinate per `ultimo_giorno` crescente. Query: `page`, `page_size`.

```http
GET /api/riserve
```
```json
{
  "items": [
    {"prenotazione_id": 55,
     "persona": {"id": 12, "nome": "Paolo", "cognome": "Riva", "email": "paolo.riva@example.org"},
     "attrezzatura": {"id": 7, "nome": "Proiettore"},
     "copia": {"id": 32, "codice_inventario": "INV-0032"},
     "data_assegnazione": "2026-12-24", "ultimo_giorno": "2026-12-26"}
  ],
  "page": 1, "page_size": 50, "total": 1
}
```
Errori: S, V.

### 2.9 Report

#### GET /api/report/utilizzo
RF-015. Non paginato.

| Query | Tipo | Validazione |
|---|---|---|
| `dal` | date | obbligatoria, ≤ `al` |
| `al` | date | obbligatoria, ≤ oggi |

```http
GET /api/report/utilizzo?dal=2026-12-01&al=2026-12-24
```
```json
{
  "dal": "2026-12-01", "al": "2026-12-24",
  "righe": [
    {"attrezzatura_id": 7, "codice": "PRJ-01", "nome": "Proiettore",
     "prestiti_iniziati": 2, "giorni_copia_prestito": 36, "giorni_copia_servizio": 72,
     "tasso_utilizzo": 50.0},
    {"attrezzatura_id": 8, "codice": "CAM-01", "nome": "Fotocamera",
     "prestiti_iniziati": 1, "giorni_copia_prestito": 9, "giorni_copia_servizio": 24,
     "tasso_utilizzo": 37.5}
  ]
}
```
Errori: S, V; 422 `INTERVALLO_NON_VALIDO` (`dal > al` oppure `al` futura).

### 2.10 Pagine e risorse statiche

| Richiesta | Senza sessione | Con sessione |
|---|---|---|
| `GET /login` e sue risorse statiche | 200 | 200 |
| `GET` di ogni altra pagina o risorsa | 303 → `/login` | 200 (404 se inesistente) |
| Qualsiasi `/api/*` salvo il login | 401 | secondo endpoint |

```http
GET /prestiti
```
```http
303 See Other
Location: /login
```

---

## 3. Modello dati

### 3.1 Diagramma

```mermaid
erDiagram
    ATTREZZATURA ||--o{ COPIA : "ha"
    COPIA ||--o{ PERIODO_SERVIZIO : "ha"
    COPIA ||--o{ PRESTITO : "oggetto di"
    PERSONA ||--o{ PRESTITO : "riceve"
    PERSONA ||--o{ PRENOTAZIONE : "effettua"
    ATTREZZATURA ||--o{ PRENOTAZIONE : "richiesta in"
    PRENOTAZIONE ||--o{ RISERVA : "ottiene"
    COPIA ||--o{ RISERVA : "assegnata in"
    PRENOTAZIONE |o--o| PRESTITO : "evasa da"
```

L'amministratore non è un'entità persistente: le credenziali vengono dalla configurazione.

### 3.2 Entità

Tutte hanno `id INTEGER PRIMARY KEY AUTOINCREMENT`.

**ATTREZZATURA**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `codice` | TEXT(50) | no | |
| `codice_norm` | TEXT | no | UNIQUE; `casefold(codice)` |
| `nome` | TEXT(200) | no | |
| `descrizione` | TEXT(2000) | sì | |

**COPIA**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `attrezzatura_id` | INTEGER | no | FK → ATTREZZATURA, RESTRICT |
| `codice_inventario` | TEXT(50) | no | |
| `codice_inventario_norm` | TEXT | no | UNIQUE |

**PERIODO_SERVIZIO**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `copia_id` | INTEGER | no | FK → COPIA, CASCADE |
| `data_inizio` | DATE | no | |
| `data_fine` | DATE | sì | `NULL` = in servizio; `data_fine >= data_inizio` |
| `motivo_fine` | TEXT | sì | `RITIRATA`, `SMARRITA`, `DANNEGGIATA`; valorizzato se e solo se `data_fine` lo è |

Indice univoco parziale: `(copia_id) WHERE data_fine IS NULL`.

**PERSONA**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `nome`, `cognome` | TEXT(100) | no | |
| `email` | TEXT(254) | no | |
| `email_norm` | TEXT | no | UNIQUE; `casefold(email)` |
| `attiva` | BOOLEAN | no | default `true` |

**PRESTITO**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `persona_id` | INTEGER | no | FK → PERSONA, RESTRICT |
| `copia_id` | INTEGER | no | FK → COPIA, RESTRICT |
| `prenotazione_id` | INTEGER | sì | FK → PRENOTAZIONE; UNIQUE |
| `data_inizio` | DATE | no | |
| `scadenza` | DATE | no | `>= data_inizio` |
| `rinnovato` | BOOLEAN | no | default `false` |
| `data_restituzione` | DATE | sì | `NULL` = attivo; `>= data_inizio` |
| `esito` | TEXT | sì | `REGOLARE`, `SMARRITA`, `DANNEGGIATA`; valorizzato se e solo se restituito |

Indice univoco parziale: `(copia_id) WHERE data_restituzione IS NULL`. Indici: `(persona_id, data_restituzione)`, `(scadenza) WHERE data_restituzione IS NULL`, `(data_inizio)`.

**PRENOTAZIONE**

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `persona_id` | INTEGER | no | FK → PERSONA, RESTRICT |
| `attrezzatura_id` | INTEGER | no | FK → ATTREZZATURA, RESTRICT |
| `creata_il` | DATETIME (UTC) | no | |
| `stato` | TEXT | no | `IN_ATTESA`, `RISERVATA`, `EVASA`, `SCADUTA`, `ANNULLATA` |
| `data_chiusura` | DATE | sì | valorizzata per gli stati chiusi |

Indice univoco parziale: `(persona_id, attrezzatura_id) WHERE stato IN ('IN_ATTESA','RISERVATA')`. Indice: `(attrezzatura_id, stato, creata_il, id)`.

**RISERVA** (assegnazione di una copia a una prenotazione, con storico)

| Attributo | Tipo | Null | Vincoli |
|---|---|---|---|
| `prenotazione_id` | INTEGER | no | FK → PRENOTAZIONE, RESTRICT |
| `copia_id` | INTEGER | no | FK → COPIA, RESTRICT |
| `data_assegnazione` | DATE | no | giorno G |
| `ultimo_giorno` | DATE | no | G + 2 |
| `stato` | TEXT | no | `ATTIVA`, `EVASA`, `SCADUTA`, `ANNULLATA`, `SOSTITUITA` |

Indici univoci parziali: `(copia_id) WHERE stato='ATTIVA'` e `(prenotazione_id) WHERE stato='ATTIVA'`.

### 3.3 Dati derivati

| Dato | Definizione |
|---|---|
| Stato copia (in quest'ordine) | `IN_PRESTITO` se ha un prestito attivo; altrimenti `FUORI_SERVIZIO` se non ha un periodo aperto; altrimenti `RISERVATA` se ha una riserva attiva; altrimenti `DISPONIBILE` |
| Prestito scaduto | `data_restituzione IS NULL AND scadenza < oggi` |
| Giorni di ritardo | `max(0, (data_restituzione o oggi) − scadenza)` |
| Blocco fino al | massimo di `data_restituzione + N` tra i prestiti restituiti con N > 0; attivo se ≥ oggi |
| Posizione in coda | rango per `(creata_il, id)` tra le prenotazioni `IN_ATTESA` dell'attrezzatura |

### 3.4 Invarianti

1. Una copia ha al massimo un prestito attivo e al massimo una riserva attiva, mai entrambi.
2. `PRENOTAZIONE.stato = RISERVATA` se e solo se ha una riserva attiva.
3. Per un'attrezzatura non coesistono copie disponibili e prenotazioni in attesa.
4. Una persona ha al massimo 3 prestiti attivi.
5. Una persona disattivata non ha prestiti attivi né prenotazioni aperte.
6. Una copia riservata è in servizio.

Gli invarianti 1 e 2 sono protetti da indici o controlli in transazione; 3–6 dai servizi di dominio. `PRAGMA foreign_keys = ON` è obbligatorio.

### 3.5 Ciclo di vita

```mermaid
stateDiagram-v2
    [*] --> IN_ATTESA: creazione
    IN_ATTESA --> RISERVATA: copia libera
    RISERVATA --> IN_ATTESA: copia fuori servizio senza sostituta
    RISERVATA --> EVASA: prestito registrato
    IN_ATTESA --> EVASA: prestito registrato
    RISERVATA --> SCADUTA: oggi > ultimo giorno
    IN_ATTESA --> ANNULLATA: annullamento o disattivazione
    RISERVATA --> ANNULLATA: annullamento o disattivazione
```

```mermaid
stateDiagram-v2
    [*] --> DISPONIBILE: creazione senza coda
    [*] --> RISERVATA: creazione con coda
    DISPONIBILE --> IN_PRESTITO: prestito
    RISERVATA --> IN_PRESTITO: prestito al titolare
    IN_PRESTITO --> DISPONIBILE: restituzione senza coda
    IN_PRESTITO --> RISERVATA: restituzione con coda
    IN_PRESTITO --> FUORI_SERVIZIO: smarrita o danneggiata
    DISPONIBILE --> FUORI_SERVIZIO: ritiro
    RISERVATA --> FUORI_SERVIZIO: ritiro
    RISERVATA --> DISPONIBILE: fine riserva senza coda
    FUORI_SERVIZIO --> DISPONIBILE: riattivazione senza coda
    FUORI_SERVIZIO --> RISERVATA: riattivazione con coda
```

---

## 4. Flussi principali

### 4.1 Accesso

```mermaid
sequenceDiagram
    actor A as Amministratore
    participant B as Backend
    A->>B: POST /api/auth/login
    alt blocco tentativi attivo
        B-->>A: 429 TROPPI_TENTATIVI
    else credenziali errate
        B->>B: registra il fallimento
        B-->>A: 401 CREDENZIALI_NON_VALIDE
    else credenziali corrette
        B->>B: azzera i fallimenti, crea la sessione
        B-->>A: 200 + cookie + token CSRF
    end
    A->>B: richiesta protetta
    alt sessione inattiva o oltre la durata massima
        B-->>A: 401 NON_AUTENTICATO (la UI torna a /login)
    else valida
        B-->>A: risposta, inattività azzerata
    end
```

### 4.2 Registrazione di un prestito

```mermaid
flowchart TD
    A[POST /api/prestiti] --> B[Transazione + allineamento riserve]
    B --> C{Persona e copia esistono?}
    C -- no --> E404[404]
    C -- sì --> D{Persona idonea?<br/>attiva, meno di 3 prestiti,<br/>nessuno scaduto, non bloccata}
    D -- no --> E1[409 PERSONA_NON_IDONEA<br/>con tutti i motivi]
    D -- sì --> F{Copia disponibile o<br/>riservata a questa persona?}
    F -- no --> E2[409 COPIA_NON_DISPONIBILE]
    F -- sì --> G[Crea prestito: scadenza = oggi + 14]
    G --> H{Prenotazione aperta per<br/>la stessa attrezzatura?}
    H -- no --> K[Commit, 201]
    H -- sì --> I[Prenotazione EVASA]
    I --> J{Aveva riservata<br/>un'altra copia?}
    J -- sì --> L[Riserva SOSTITUITA<br/>assegna la copia liberata]
    J -- no --> K
    L --> K
```

### 4.3 Restituzione

```mermaid
flowchart TD
    A[POST /api/prestiti/id/restituzione] --> B[Transazione + allineamento]
    B --> C{Prestito attivo?}
    C -- no --> E[404 / 409]
    C -- sì --> D[data_restituzione = oggi<br/>N = max 0, oggi - scadenza]
    D --> F[Se N > 0: blocco fino a oggi + N<br/>o data più lontana già presente]
    F --> G{Esito}
    G -- smarrita / danneggiata --> H[Chiude il periodo di servizio]
    G -- regolare --> I{Coda non vuota?}
    I -- sì --> J[Riserva la copia al primo<br/>ultimo giorno = oggi + 2]
    I -- no --> K[Copia disponibile]
    H --> L[Commit, 200]
    J --> L
    K --> L
```

### 4.4 Prenotazione, riserva e ritiro

```mermaid
sequenceDiagram
    actor A as Amministratore
    participant S as Sistema
    A->>S: prenota (persona P1, attrezzatura)
    S-->>A: IN_ATTESA, posizione 1
    A->>S: restituzione di una copia (giorno G)
    S->>S: riserva la copia a P1, ultimo giorno G+2
    A->>S: consulta /riserve
    S-->>A: P1 da avvisare
    alt P1 ritira entro G+2 ed è idonea
        A->>S: prestito della copia a P1
        S-->>A: prenotazione EVASA
    else termine superato
        A->>S: qualsiasi richiesta da G+3
        S->>S: P1 SCADUTA, copia al successivo con G' = G+3
        S-->>A: stato aggiornato
    end
```

### 4.5 Allineamento delle riserve

```
allinea(oggi):
    finché esiste una riserva ATTIVA con ultimo_giorno < oggi:
        r = quella con ultimo_giorno minore
            (a parità: prenotazione con (creata_il, id) minore)
        r.stato = SCADUTA
        r.prenotazione.stato = SCADUTA; data_chiusura = r.ultimo_giorno + 1
        p = prima prenotazione IN_ATTESA della stessa attrezzatura
        se p esiste:
            G = r.ultimo_giorno + 1
            crea riserva(p, r.copia, data_assegnazione = G, ultimo_giorno = G + 2)
            p.stato = RISERVATA
        # altrimenti la copia risulta disponibile
```

Esempio: copia riservata a P1 il 10 (valida fino al 12), coda P2, P3; applicazione ferma fino al 20. P1 scade; P2 riceve la riserva 13–15 e scade; P3 riceve 16–18 e scade; il 20 la copia è disponibile.

### 4.6 Messa fuori servizio

```mermaid
flowchart TD
    A[POST /api/copie/id/fuori-servizio] --> B{Copia in prestito<br/>o già fuori servizio?}
    B -- sì --> E[409]
    B -- no --> C[Chiude il periodo di servizio]
    C --> D{Era riservata?}
    D -- no --> OK[200]
    D -- sì --> F[Riserva SOSTITUITA]
    F --> G{Altra copia disponibile?}
    G -- sì --> H[Nuova riserva con stesse date]
    G -- no --> I[Prenotazione IN_ATTESA<br/>posizione originaria]
    H --> OK
    I --> OK
```

### 4.7 Importazione CSV

```mermaid
flowchart TD
    A[Upload] --> B{Dimensione ≤ 5 MB?}
    B -- no --> E1[413]
    B -- sì --> C{UTF-8 e intestazione corretta?}
    C -- no --> E2[422 CSV_NON_VALIDO]
    C -- sì --> D{Righe ≤ 5000?}
    D -- no --> E2
    D -- sì --> F[Valida tutte le righe<br/>raccogliendo gli errori]
    F --> G{Errori?}
    G -- sì --> E2
    G -- no --> H[Transazione unica:<br/>attrezzature, copie, periodi]
    H --> I[Riserve alle code, in ordine di riga]
    I --> J[200 con conteggi]
```

### 4.8 Disattivazione di una persona

```mermaid
flowchart TD
    A[Disattiva] --> B{Prestiti attivi?}
    B -- sì --> E[409]
    B -- no --> C[Persona non attiva]
    C --> D[Annulla tutte le prenotazioni aperte]
    D --> F[Assegna le copie liberate ai successivi]
    F --> G[200]
```

---

## 5. Regole di business

### 5.1 Accesso e sicurezza

- **BR-01** — Sessione: token casuale ≥ 128 bit, nuovo a ogni login. Scade dopo 30 minuti di inattività e comunque 8 ore dopo il login (PA-01).
- **BR-02** — Dopo 5 login falliti consecutivi entro 5 minuti, ogni tentativo (anche corretto) è rifiutato per 5 minuti dal quinto fallimento. I tentativi rifiutati non prolungano il blocco. Un login riuscito azzera il contatore. Il contatore è unico per l'applicazione (PA-07).
- **BR-03** — Il token CSRF è legato alla sessione ed è richiesto per `POST`, `PUT`, `DELETE`, logout incluso, escluso il login.
- **BR-04** — Password e token non compaiono nei log.

### 5.2 Persone e catalogo

- **BR-05** — Idoneità: persona attiva **e** prestiti attivi < 3 **e** nessun prestito scaduto **e** (nessun blocco o `oggi > blocco_fino_al`). Tutti i motivi violati sono riportati.
- **BR-06** — La disattivazione richiede zero prestiti attivi; annulla le prenotazioni aperte; conserva lo storico.
- **BR-07** — Confronti di unicità e ricerche usano il `casefold` Unicode (non `NOCASE` di SQLite, limitato all'ASCII). Le ricerche trattano `%` e `_` come caratteri letterali.
- **BR-08** — Un'attrezzatura è prenotabile solo se ha almeno una copia in servizio. Se l'ultima copia in servizio viene ritirata, le prenotazioni in attesa restano aperte (PA-03).
- **BR-09** — Eliminazione: attrezzatura senza copie, prestiti e prenotazioni; copia senza prestiti e riserve; persona senza prestiti e prenotazioni.

### 5.3 Prestiti, rinnovo, restituzione

- **BR-10** — `data_inizio = oggi`; `scadenza = data_inizio + 14`. Nessuna retrodatazione.
- **BR-11** — Rinnovo ammesso se: prestito attivo, `rinnovato = false`, `oggi ≤ scadenza`, nessuna prenotazione aperta sull'attrezzatura. Nuova `scadenza = scadenza + 7`. L'idoneità della persona non conta.
- **BR-12** — `N = max(0, data_restituzione − scadenza)`.
- **BR-13** — Se N > 0, `blocco_fino_al = max(blocco_esistente, data_restituzione + N)`. I blocchi non si sommano. La persona è idonea (salvo altri motivi) dal giorno successivo.
- **BR-14** — `SMARRITA` e `DANNEGGIATA` chiudono il prestito con le stesse regole di ritardo e blocco, etichettano il prestito e mettono la copia fuori servizio. La copia può essere riattivata.
- **BR-15** — Il limite di 3 conta tutti i prestiti attivi, scaduti inclusi. È ammesso più di un prestito attivo della stessa attrezzatura.

Casi limite sulle date (oggetto di test):

| Caso | Dati | Esito |
|---|---|---|
| Restituzione in scadenza | scadenza 10/03, resa 10/03 | N = 0, nessun blocco |
| Restituzione in ritardo | scadenza 10/03, resa 13/03 | bloccata fino al 16/03 incluso; idonea dal 17/03 |
| Rinnovo nel giorno di scadenza | scadenza 10/03, oggi 10/03 | ammesso, nuova scadenza 17/03 |
| Rinnovo il giorno dopo | scadenza 10/03, oggi 11/03 | rifiutato `PRESTITO_SCADUTO` |
| Riserva ultimo giorno | G = 10/03, oggi 12/03 | ritiro ammesso |
| Riserva oltre termine | G = 10/03, oggi 13/03 | `SCADUTA` |
| Cambio mese e anno | inizio 24/12/2026 | scadenza 07/01/2027 |
| Anno bisestile | inizio 20/02/2028 | scadenza 05/03/2028 |

### 5.4 Prenotazioni e riserve

- **BR-16** — Creazione: persona attiva; almeno una copia in servizio; nessuna copia disponibile; nessuna prenotazione aperta né prestito attivo della persona per l'attrezzatura. Blocco, limite e prestiti scaduti non impediscono di prenotare.
- **BR-17** — Coda FIFO per `(creata_il, id)`.
- **BR-18** — Ogni copia che diventa libera e in servizio è riservata subito alla prima prenotazione in attesa, anche se la persona non è idonea.
- **BR-19** — `ultimo_giorno = G + 2`. La riserva scaduta chiude la prenotazione senza rientro in coda.
- **BR-20** — L'allineamento (§4.5) precede ogni lettura o scrittura di dominio; usa date teoriche ed è idempotente.
- **BR-21** — Annullamento e disattivazione liberano l'eventuale copia, assegnata al successivo con G = oggi.
- **BR-22** — Ritiro di una copia riservata: la prenotazione passa a un'altra copia disponibile conservando G e `ultimo_giorno`; se non c'è, torna `IN_ATTESA` mantenendo `creata_il`. Alla successiva assegnazione G è la nuova data.
- **BR-23** — Il prestito a una persona con prenotazione aperta per l'attrezzatura la chiude come `EVASA`; se è prestata una copia diversa da quella riservata, quest'ultima è liberata.

### 5.5 Importazione

- **BR-30** — Il file è letto con un parser RFC 4180; il BOM è ignorato; l'intestazione deve coincidere per nomi e ordine. Le righe finali vuote sono ignorate. Un file con sola intestazione è valido e non importa nulla.
- **BR-31** — Ai campi si applicano le stesse validazioni delle API. `riga` è il numero del record, con l'intestazione = 1 (un campo multilinea non aumenta il conteggio).
- **BR-32** — Codice già esistente: le copie sono aggiunte; `nome` e `descrizione` del file restano obbligatori secondo RF-005 ma non aggiornano i dati. Codice nuovo su più righe: `nome` e `descrizione` devono essere identici.
- **BR-33** — Importazione atomica: con almeno un errore non è scritto nulla e sono elencati tutti gli errori rilevati.

### 5.6 Report di utilizzo

- **BR-40** — Intervallo valido: `dal ≤ al ≤ oggi`, estremi inclusi.
- **BR-41** — Prestiti iniziati: `dal ≤ data_inizio ≤ al`.
- **BR-42** — Giorni in prestito di una copia: unione degli intervalli `[data_inizio, data_restituzione o oggi]` intersecata con `[dal, al]`. Più prestiti nello stesso giorno contano una volta.
- **BR-43** — Giorni in servizio: unione dei periodi di servizio (estremi inclusi; periodo aperto fino a oggi) **e** degli intervalli di prestito, intersecata con `[dal, al]`. Il giorno del ritiro conta come in servizio (PA-06).
- **BR-44** — Per attrezzatura: somma sulle copie; `tasso = prestito / servizio × 100`, arrotondato a una cifra decimale (mezzo per eccesso). Sono escluse le attrezzature con `servizio = 0`.
- **BR-45** — Ordine: tasso non arrotondato decrescente, poi codice crescente.

Esempio su 24 giorni (01/12–24/12) con una copia sempre in servizio e due prestiti 01/12–05/12 e 05/12–08/12: giorni in prestito = 8 (il 05/12 conta una volta), giorni in servizio = 24, tasso 33,3%.

### 5.7 Concorrenza e qualità

- **BR-50** — Precondizioni e modifiche avvengono nella stessa transazione: di due richieste concorrenti sulla stessa copia, sul terzo prestito o sullo stesso rinnovo, la seconda riceve 409.
- **BR-51** — La UI disabilita il pulsante durante l'invio e, dopo un 409, ricarica i dati.
- **BR-52** — Con il volume di riferimento: consultazioni e operazioni p95 ≤ 1 s, report a 365 giorni ≤ 3 s, importazione di 5.000 righe ≤ 30 s. Le liste calcolano conteggi con query aggregate (senza N+1); il report unisce intervalli in memoria, senza espandere una riga per giorno nel database.
- **BR-53** — I test pytest sostituiscono il Clock e si eseguono con un solo comando (`pytest`).

### 5.8 Tracciabilità

| Requisito | Endpoint | Regole |
|---|---|---|
| RF-001, 002 | `/api/auth/*`, §2.10 | BR-01–04 |
| RF-003 | `/api/attrezzature` | BR-07, 09 |
| RF-004 | copie | BR-08, 09, 18, 22 |
| RF-005 | `/api/importazioni/catalogo` | BR-30–33 |
| RF-006, 007 | `/api/persone` | BR-05–07, 09 |
| RF-008 | `POST /api/prestiti` | BR-05, 10, 15, 23 |
| RF-009 | rinnovo | BR-11 |
| RF-010 | restituzione | BR-12–14 |
| RF-011, 012 | prenotazioni, riserve | BR-16–23 |
| RF-013 | attrezzature, prestiti, riserve | BR-20 |
| RF-014 | `/api/prestiti/scaduti` | — |
| RF-015 | `/api/report/utilizzo` | BR-40–45 |

---

## 6. Punti da confermare

| ID | Punto | Scelta adottata in questo documento |
|---|---|---|
| PA-01 | **Contraddizione**: RF-002 prevede la scadenza dopo 30 minuti di inattività, A-02 "dopo 8 ore sempre" | Entrambi i limiti: 30 minuti di inattività e 8 ore di durata massima, configurabili |
| PA-02 | Riferimenti sfasati nei requisiti: RNF-014 cita A-17 (è A-16), RNF-015 cita A-18 (è A-17), RNF-016 cita A-19 inesistente (è A-18) | Applicato il contenuto pertinente: fuso unico, uso desktop, lingua italiana |
| PA-03 | Sorte delle prenotazioni in attesa se non restano copie in servizio | Restano aperte, annullabili a mano |
| PA-04 | Maiuscole/minuscole nell'unicità di codice attrezzatura e codice inventario | Non distinte |
| PA-05 | Lunghezze massime dei campi, non indicate nei requisiti | Valori del §2 |
| PA-06 | Conteggio in RF-015 del giorno di ritiro di una copia; effetto dell'eliminazione di una copia sui report passati | Il giorno conta; la copia eliminata esce anche dai report passati |
| PA-07 | RNF-008: ambito del blocco dei login | Globale: chi raggiunge la pagina di login può bloccare temporaneamente anche l'amministratore |
| PA-08 | A-11 è formulata in modo poco chiaro | Esito `SMARRITA` o `DANNEGGIATA` sul prestito, con normali ritardo e blocco |
