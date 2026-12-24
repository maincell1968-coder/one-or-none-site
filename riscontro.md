# RISCONTRO

Non devi capire il codice. Devi poter verificare ciò che fa.

> «Funziona» è una risposta. «Fammi vedere» è una prova.

RISCONTRO non controlla se un agente ha lavorato tanto, se ha scritto codice elegante o se è convinto del risultato. Controlla se ciò che è stato promesso esiste, funziona ed è verificabile da chi lo ha richiesto.

Ogni cancello ha tre stati: SUPERATO (esiste una prova osservabile), BLOCCATO (manca una prova o qualcosa non funziona), DEROGA REGISTRATA (il proprietario accetta consapevolmente di proseguire senza quella prova). Un cancello saltato non diventa mai un cancello superato. Se un cancello non si applica, viene registrato come NON APPLICABILE con motivazione scritta, mai considerato superato.

Fratello di FONDAMENTA, di Stefano Pirani. Per chi costruisce con agenti AI senza essere programmatore.

## Cancello 0 — La promessa
Errore: l'agente consegna un'applicazione completa, ma manca proprio la funzione per cui era stata commissionata. Nessuno aveva scritto cosa significasse davvero "finito".
Domanda: che cosa devo riuscire a fare, concretamente, per poter dire che hai mantenuto la promessa? La risposta descrive un risultato osservabile, non un'attività tecnica.
Deroga: "Autorizzo a procedere senza aver definito il risultato verificabile. Accetto il rischio di ricevere un lavoro tecnicamente completo ma diverso da quello che volevo."

## Cancello 1 — La consegna
Errore: l'agente dichiara "ho implementato tutto", ma il proprietario non sa dove aprire il risultato, quale versione sta guardando o se le modifiche siano davvero presenti.
Domanda: dove posso vedere e provare esattamente quello che dici di aver completato? Serve qualcosa di accessibile, non una descrizione.
Deroga: "Autorizzo a procedere senza aver visto il risultato consegnato. Accetto che il completamento sia, per ora, soltanto una dichiarazione dell'agente."

## Cancello 2 — La prova
Errore: l'agente mostra una schermata perfetta; il proprietario preme un pulsante e non succede nulla. La dimostrazione mostrava l'aspetto, non il funzionamento.
Domanda: quale azione posso compiere io, senza il tuo aiuto, per dimostrare che questa funzione lavora davvero? Se serve una spiegazione tecnica per capire se ha funzionato, la prova non è ancora sufficiente.
Deroga: "Autorizzo a procedere senza aver eseguito personalmente la prova. Accetto il rischio che il risultato mostrato non corrisponda a un funzionamento reale."

## Cancello 3 — Il caso contrario
Errore: un modulo funziona quando tutti i campi sono corretti; poi qualcuno lascia un campo vuoto, inserisce un dato sbagliato o ripete un'operazione, e il sistema produce un risultato errato.
Domanda: fammi provare un caso in cui questa funzione dovrebbe rifiutare, fermarsi o segnalare un errore. Che cosa deve succedere? Serve almeno una prova significativa di ciò che non dovrebbe essere accettato.
Deroga: "Autorizzo a procedere senza aver verificato un caso contrario. Accetto il rischio che la funzione lavori soltanto nelle condizioni ideali."

## Cancello 4 — La persistenza
Errore: un utente inserisce informazioni, vede la conferma e chiude l'applicazione; quando torna, le informazioni sono scomparse. L'agente aveva verificato che i dati comparissero sullo schermo, non che venissero conservati.
Domanda: se chiudo e riapro l'applicazione, ritrovo ciò che deve essere conservato? La prova deve essere eseguita dal proprietario, senza l'intervento dell'agente.
Deroga: "Autorizzo a procedere senza aver verificato che le informazioni vengano conservate. Accetto il rischio che dati apparentemente salvati vadano perduti alla chiusura o alla riapertura dell'applicazione."

## Cancello 5 — Le regressioni
Errore: l'agente corregge un problema nella registrazione degli utenti; la registrazione adesso funziona, ma una modifica ha compromesso l'accesso degli utenti già registrati. L'agente ha verificato la correzione, non ciò che la correzione potrebbe aver rotto.
Domanda: dopo questa modifica, ciò che funzionava prima funziona ancora? La prova deve riguardare almeno le funzioni precedenti che la modifica potrebbe aver compromesso. Non basta che l'agente dichiari di non averle toccate.
Deroga: "Autorizzo a procedere senza aver verificato che le funzioni precedenti continuino a funzionare. Accetto il rischio che la modifica abbia introdotto problemi in parti del prodotto che prima funzionavano."

## Cancello 6 — Il confine
Errore: una funzione opera correttamente, ma può essere utilizzata da chi non dovrebbe, mostra informazioni riservate o compie azioni non autorizzate. Funzionare non significa essere sicuro.
Domanda: chi può utilizzare questa funzione, quali informazioni può vedere e quali azioni non deve poter compiere? La risposta deve essere accompagnata da una prova pertinente. Con dati personali, pagamenti o operazioni irreversibili, una dimostrazione dell'agente non equivale a una verifica professionale di sicurezza.
Deroga: "Autorizzo a proseguire soltanto in un ambiente di prova isolato, senza dati reali né operazioni irreversibili, pur non avendo verificato completamente i confini di accesso e autorizzazione. La deroga non autorizza la pubblicazione o l'utilizzo reale."

## Cancello 7 — La prova indipendente
Errore: l'agente scrive il lavoro, lo prova, interpreta il risultato e dichiara che è corretto. Un errore nella realizzazione può ripetersi identico nella verifica.
Domanda: quale prova può eseguire qualcuno che non ha costruito questa funzione, senza fidarsi delle tue conclusioni? Può essere il proprietario, un altro agente o una persona competente. Chi controlla deve poter arrivare anche a un risultato diverso da quello dichiarato dall'autore.
Deroga: "Autorizzo a procedere senza una verifica indipendente. Accetto che il giudizio di correttezza provenga esclusivamente da chi ha realizzato il lavoro."

## Cancello 8 — Il verdetto
Errore: dopo molte modifiche il proprietario domanda "quindi è tutto pronto?" e l'agente risponde di sì, senza distinguere ciò che è stato provato, ciò che è stato soltanto dichiarato e ciò che rimane sconosciuto.
Domanda: che cosa posso considerare verificato, che cosa non è stato verificato e che cosa mi impedisce di usare il risultato per lo scopo previsto? La risposta distingue risultati dimostrati, prove fallite, prove mancanti, deroghe ancora aperte e limiti d'utilizzo.
Deroga: "Autorizzo a chiudere questa fase senza un verdetto completo. Accetto che il lavoro rimanga formalmente non verificato e non autorizzato all'utilizzo reale."

## La regola finale
RISCONTRO non certifica che un software sia privo di difetti. Non sostituisce un programmatore, un collaudo specialistico o una verifica di sicurezza. Impedisce una cosa più semplice e frequente: confondere la sicurezza con cui un agente risponde con la qualità del lavoro che ha prodotto.

Ogni deroga conserva: il cancello saltato, la prova mancante, il rischio accettato, chi ha autorizzato il salto, la data della decisione, la condizione necessaria per chiudere la deroga. L'agente può proporre una deroga. Non può autorizzarla da solo.

> Chi costruisce può dichiarare. Chi verifica deve poter smentire.

— Stefano Pirani, One Or None
