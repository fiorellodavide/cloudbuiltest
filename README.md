# Guida alla build e al deploy di Hello World

Questa guida descrive come distribuire una funzione HTTP privata Python 3.13
di seconda generazione con un trigger Cloud Build. La funzione restituisce
`Hello World!`.

## Come funziona

1. Un evento sul repository avvia il trigger Cloud Build.
2. Il trigger esegue `cloudbuild.yml` con il service account `hello-deploy`.
3. La build esegue `gcloud functions deploy` usando i sorgenti in `hello-world`.
4. Il deploy avvia una seconda build come `hello-deploy` per creare
   l'immagine container e distribuisce la funzione come servizio Cloud Run.
5. La funzione in esecuzione usa il service account `hello-runtime`. Solo le
   identita autorizzate possono invocarla.

| File | Scopo |
| --- | --- |
| `cloudbuild.yml` | Configura la build, il deploy e i log del trigger. |
| `hello-world/main.py` | Contiene la funzione HTTP `hello_world`. |
| `hello-world/requirements.txt` | Definisce la dipendenza Functions Framework. |

### Parametri della build

| Parametro | Valore predefinito | Significato |
| --- | --- | --- |
| `_REGION` | `europe-west1` | Regione della funzione. |
| `_RUNTIME_SA` | `hello-runtime` | Nome dell'account runtime, senza dominio. |
| `PROJECT_ID` | Progetto della build | Sostituzione fornita automaticamente da Cloud Build. |

Il file distribuisce `hello-world` con il runtime `python313` e l'entry point
`hello_world`. I log della build del trigger sono inviati a Cloud Logging
tramite `CLOUD_LOGGING_ONLY`. Il service account del trigger si seleziona nella
configurazione del trigger. Il file specifica `hello-deploy` separatamente
come account della build interna tramite `--build-service-account`.

## Preparazione

### Abilitare le API

Nel progetto Google Cloud con fatturazione attiva, abilitare:

- [Cloud Build API](https://console.cloud.google.com/apis/library/cloudbuild.googleapis.com)
- [Cloud Functions API](https://console.cloud.google.com/apis/library/cloudfunctions.googleapis.com)
- [Cloud Run Admin API](https://console.cloud.google.com/apis/library/run.googleapis.com)
- [Cloud Resource Manager API](https://console.cloud.google.com/apis/library/cloudresourcemanager.googleapis.com)
- [Artifact Registry API](https://console.cloud.google.com/apis/library/artifactregistry.googleapis.com)
- [Cloud Logging API](https://console.cloud.google.com/apis/library/logging.googleapis.com)
- [Cloud Storage API](https://console.cloud.google.com/apis/library/storage.googleapis.com)

L'abilitazione richiede `serviceusage.services.enable`, ad esempio tramite
`roles/serviceusage.serviceUsageAdmin`, all'utente amministratore. Non e
necessario assegnare tale ruolo a `hello-deploy`. Dopo l'abilitazione attendere
la propagazione delle modifiche.

### Creare e autorizzare gli account dalla console

1. Aprire [Account di servizio](https://console.cloud.google.com/iam-admin/serviceaccounts)
   e selezionare il progetto Google Cloud con fatturazione attiva.
2. Se non esistono gia, creare gli account `hello-deploy` e `hello-runtime`
   tramite **Crea account di servizio**. Non assegnare ruoli a `hello-runtime`:
   questa funzione non accede ad altre risorse Google Cloud.
3. Nell'elenco degli account, cliccare l'indirizzo email di `hello-runtime`.
4. Aprire la scheda **Autorizzazioni** o **Entita con accesso** e, nella
   sezione delle entita con accesso all'account, cliccare **Concedi accesso**.
5. Inserire `hello-deploy@PROJECT_ID.iam.gserviceaccount.com` come entita,
   sostituendo `PROJECT_ID` con l'ID del progetto.
6. Selezionare **Utente account di servizio** (`roles/iam.serviceAccountUser`)
   e salvare. Il ruolo e assegnato a `hello-deploy` sulla sola risorsa
   `hello-runtime`.

Se non e possibile concedere l'accesso, chiedere a un amministratore di
verificare i permessi sulla policy dell'account, incluso
`iam.serviceAccounts.setIamPolicy`.

### Ruoli del service account di deploy

Per concedere ruoli al service account del trigger dalla console:

1. Aprire [IAM](https://console.cloud.google.com/iam-admin/iam) e selezionare
   il progetto.
2. Cliccare **Concedi accesso**, inserire
   `hello-deploy@PROJECT_ID.iam.gserviceaccount.com` e scegliere i ruoli.

Tra i ruoli documentati da Google per il deploy di funzioni ci sono quelli
seguenti. Sono ruoli predefiniti, alcuni ampi, e non rappresentano
necessariamente il minimo o un elenco completo per il deploy.

| Ruolo | Utilizzo |
| --- | --- |
| `roles/cloudfunctions.developer` | Creare e aggiornare la funzione. |
| `roles/run.admin` | Gestire il servizio Cloud Run associato. |
| `roles/storage.admin` | Gestire risorse Cloud Storage; a livello progetto include tutti i bucket. |
| `roles/logging.logWriter` | Scrivere i log della build. |

Per ridurre i privilegi, valutare gli ambiti e i permessi effettivamente
necessari; un set minimo non e stato verificato per questo progetto.
La build del trigger potrebbe richiedere la lettura del bucket sorgente:
`roles/storage.objectViewer` sul bucket consente la lettura ed e gia coperto
da `roles/storage.admin` se quest'ultimo si applica al medesimo bucket.

L'assegnazione di `roles/iam.serviceAccountUser` a `hello-deploy` su
`hello-runtime`, descritta sopra, e separata dai ruoli sul progetto.

### Alternativa PowerShell

Per abilitare le API e creare gli account da PowerShell, sostituire l'ID del
progetto ed eseguire i comandi seguenti. Se gli account esistono gia, non
eseguire nuovamente i comandi di creazione:

```powershell
$ProjectId = "PROJECT_ID"
$Region = "europe-west1"
$DeploySA = "hello-deploy@$ProjectId.iam.gserviceaccount.com"
$RuntimeSA = "hello-runtime@$ProjectId.iam.gserviceaccount.com"

gcloud services enable cloudbuild.googleapis.com cloudfunctions.googleapis.com run.googleapis.com cloudresourcemanager.googleapis.com artifactregistry.googleapis.com logging.googleapis.com storage.googleapis.com --project=$ProjectId
gcloud iam service-accounts create hello-deploy --project=$ProjectId
gcloud iam service-accounts create hello-runtime --project=$ProjectId
```

Per assegnare da PowerShell i ruoli elencati sopra e autorizzare
`hello-deploy` a usare `hello-runtime`:

```powershell
$Roles = @(
  "roles/cloudfunctions.developer",
  "roles/run.admin",
  "roles/storage.admin",
  "roles/logging.logWriter"
)
foreach ($Role in $Roles) {
  gcloud projects add-iam-policy-binding $ProjectId --member="serviceAccount:$DeploySA" --role=$Role
}
gcloud iam service-accounts add-iam-policy-binding $RuntimeSA --project=$ProjectId --member="serviceAccount:$DeploySA" --role=roles/iam.serviceAccountUser
```

Limitare i ruoli e il loro ambito alle risorse necessarie quando possibile.
Chi crea o modifica il trigger deve disporre dei permessi Cloud Build appropriati
e di `roles/iam.serviceAccountUser` su `hello-deploy`. Per concedere quest'ultimo
ruolo dalla console, aprire **Account di servizio**, selezionare
`hello-deploy` e concedere l'accesso al proprio utente nella scheda delle entita
con accesso. Questo permesso e distinto da quello di `hello-deploy` su
`hello-runtime`.

### Service account della build interna

Il trigger esegue il deploy come `hello-deploy`. Durante il deploy, Cloud
Functions avvia una **seconda build** per trasformare il codice sorgente
nell'immagine container della funzione.

`cloudbuild.yml` configura esplicitamente `hello-deploy` anche per questa
build con `--build-service-account`. Questo evita di selezionare
implicitamente l'account Compute predefinito
`616287293183-compute@developer.gserviceaccount.com` segnalato nei precedenti
log del progetto `test-518415`.

Oltre ai permessi per il deploy, `hello-deploy` deve poter leggere i sorgenti
dai bucket della funzione, scrivere i log e pubblicare l'immagine nel
repository Artifact Registry. Per i ruoli e gli ambiti raccomandati, vedere
la [configurazione del service account di build](https://cloud.google.com/functions/docs/building#provide_a_service_account_for_building_functions).
Verificare inoltre gli eventuali permessi di utilizzo dell'account e dei
service agent richiesti dal progetto. I ruoli sopra elencati non costituiscono
una verifica che la build abbia gia tutti i permessi necessari.

Riutilizzare lo stesso account semplifica la configurazione, ma unisce i
privilegi della build e del deploy. Per isolarli, usare un account distinto
per la build interna e aggiornare `--build-service-account`.

## Creare ed eseguire il trigger

1. Pubblicare i file nel repository Git e collegare il repository a Cloud Build.
2. Aprire [Trigger Cloud Build](https://console.cloud.google.com/cloud-build/triggers)
   e creare un trigger nel progetto.
3. Scegliere regione, evento e branch del repository. Usare la stessa regione
   della funzione: il valore predefinito di `_REGION` e `europe-west1`.
4. Come configurazione selezionare **File di configurazione Cloud Build** e
   indicare `cloudbuild.yml` nella radice del repository.
5. Selezionare `hello-deploy` come service account del trigger. Se necessario,
   sovrascrivere `_REGION` o `_RUNTIME_SA` nelle sostituzioni del trigger.
6. Salvare e avviare il trigger oppure generare l'evento configurato. La build
   usa i file della revisione Git selezionata: le modifiche locali non
   pubblicate non vengono distribuite.

Per seguire l'esecuzione, aprire **Cloud Build → Cronologia build**, selezionare
la build del trigger e controllare i log. Il deploy puo avviare una build
interna separata, i cui log sono consultabili nella cronologia Cloud Build.

Se `hello-deploy` non compare nella selezione, verificare progetto, esistenza
e stato dell'account e che l'utente che crea il trigger abbia
`roles/iam.serviceAccountUser` su `hello-deploy`; attendere la propagazione e
riaprire la pagina.

## Verifica della funzione

La funzione non consente invocazioni anonime. Concedere `roles/run.invoker`
sul servizio Cloud Run `hello-world` all'identità che deve invocarla.
Ad esempio, un utente autorizzato può ottenere l'URL e invocarla con:

```powershell
$ProjectId = "PROJECT_ID"
$Region = "europe-west1"
$Url = gcloud functions describe hello-world --gen2 --region=$Region --project=$ProjectId --format="value(serviceConfig.uri)"
$Token = gcloud auth print-identity-token
Invoke-RestMethod -Uri $Url -Headers @{ Authorization = "Bearer $Token" }
```

Sostituire `PROJECT_ID` e, se necessario, la regione. La risposta attesa e
`Hello World!`. Il comando richiede un'identita `gcloud` autenticata, autorizzata
a leggere la configurazione della funzione e a invocare il servizio.

## Risoluzione dei problemi

- **`SERVICE_DISABLED` per `cloudfunctions.googleapis.com`:** abilitare Cloud
  Functions API, attendere qualche minuto e riavviare il trigger.
- **`SERVICE_DISABLED` per `cloudresourcemanager.googleapis.com`:** abilitare
  Cloud Resource Manager API, attendere e riprovare.
- **Avviso per `run.googleapis.com` non abilitata:** abilitare Cloud Run Admin
  API prima di riprovare il deploy.
- **Avviso che suggerisce `roles/storage.admin`:** e un ruolo ampio sul
  progetto. Si puo seguire la configurazione documentata da Google oppure
  verificare gli eventuali errori di accesso per restringere le autorizzazioni.
- **`iam.serviceAccounts.actAs` negato:** controllare sul log quale account
  richiede l'autorizzazione e chi la deve ricevere. Se il log cita ancora
  l'account Compute predefinito, verificare che il trigger esegua la revisione
  del repository contenente `--build-service-account`.

L'abilitazione delle API non risolve necessariamente altri errori di IAM:
controllare i log della nuova build se il deploy continua a fallire.

## Costi

L'abilitazione delle API non comporta di per se un costo fisso. Il deploy e
l'esecuzione possono consumare Cloud Build, Cloud Run, Cloud Storage, Artifact
Registry e Cloud Logging. Le quote gratuite dipendono dal servizio e sono
condivise in base alle condizioni dell'account di fatturazione; un costo zero
non e garantito. Un budget con avvisi in Cloud Billing aiuta a monitorare la
spesa, ma non la blocca automaticamente.

Consultare i prezzi aggiornati di [Cloud Run](https://cloud.google.com/run/pricing)
e [Cloud Build](https://cloud.google.com/build/pricing).

Fonti: [deploy di funzioni con Cloud Build](https://cloud.google.com/build/docs/deploying-builds/deploy-functions),
[service account personalizzati](https://cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts).
