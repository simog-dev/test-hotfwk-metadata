# Prestito attrezzature

Applicazione web per gestire il prestito di attrezzature aziendali: cosa è
disponibile, chi ha preso cosa, quando deve restituirlo e chi è in attesa.

## Chi la usa
Solo un amministratore, che accede con username e password. Le persone che
prendono in prestito le attrezzature non accedono: sono anagrafiche gestite
dall'amministratore.

## Cosa deve fare
- Gestire il catalogo delle attrezzature, ciascuna con una o più copie, anche
  importandolo da un file CSV.
- Gestire l'anagrafica delle persone.
- Registrare prestiti, restituzioni e rinnovi.
- Gestire le prenotazioni quando un'attrezzatura non è disponibile.
- Mostrare i prestiti scaduti e l'utilizzo delle attrezzature in un periodo.

Tutte le funzioni sono disponibili da una UI web semplice.

## Regole
- Un prestito dura 14 giorni e si può rinnovare una sola volta, per 7 giorni, se
  non è scaduto e nessuno ha prenotato l'attrezzatura.
- Ogni persona può avere al massimo 3 prestiti attivi.
- Le prenotazioni seguono l'ordine di arrivo. Quando una copia rientra, resta
  riservata per 2 giorni al primo in attesa, poi passa al successivo.
- Chi ha un prestito scaduto non può prenderne altri. Dopo la restituzione resta
  bloccato per tanti giorni quanti sono quelli di ritardo.

## Scelte tecnologiche
- Backend: Python 3.12, FastAPI, SQLAlchemy.
- Database: SQLite.
- UI: HTML, CSS e JavaScript, senza framework, servita dal backend.
- Test: pytest.
- Deployment: Docker, con un solo container avviabile tramite Docker Compose. I
  dati sopravvivono al riavvio e le credenziali dell'amministratore si
  configurano dall'esterno.

## Fuori ambito
Altri ruoli utente, registrazione, notifiche e integrazioni con sistemi esterni.