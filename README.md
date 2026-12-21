# Guida alla build e al deploy di Hello World

Questa guida descrive come distribuire una funzione HTTP privata Python 3.13
di seconda generazione in `prod-518415` con un trigger Cloud Build in DEV
(`test-518415`). La funzione restituisce `Hello World!`.

## Come funziona

1. Un evento sul repository avvia il trigger Cloud Build.
2. Il trigger in DEV esegue `cloudbuild.yml` come `hello-deploy` di DEV.
3. La build esegue `gcloud functions deploy` usando i sorgenti in `hello-world`.
4. Il deploy in PROD avvia una seconda build come `hello-build` di PROD per creare
   l'immagine container e distribuisce la funzione come servizio Cloud Run.
5. La funzione in esecuzione usa il service account `hello-runtime` di PROD. Solo le
   identita autorizzate possono invocarla.

| File | Scopo |
| --- | --- |
| `cloudbuild.yml` | Configura la build, il deploy e i log del trigger. |
| `hello-world/main.py` | Contiene la funzione HTTP `hello_world`. |
| `hello-world/requirements.txt` | Definisce la dipendenza Functions Framework. |

### Parametri della build

| Parametro | Valore predefinito | Significato |
| --- | --- | --- |
| `_TARGET_PROJECT_ID` | `prod-518415` | Progetto di destinazione della funzione e dei suoi account. |
| `_REGION` | `europe-west1` | Regione della funzione. |
| `_RUNTIME_SA` | `hello-runtime` | Nome dell'account runtime, senza dominio. |
| `PROJECT_ID` | Progetto della build | Sostituzione fornita automaticamente da Cloud Build. |

Il file distribuisce `hello-world` con il runtime `python313` e l'entry point
`hello_world`. I log della build del trigger sono inviati a Cloud Logging
tramite `CLOUD_LOGGING_ONLY`. Il service account del trigger si seleziona nella
configurazione del trigger. Il file specifica `hello-build` separatamente
come account della build interna tramite `--build-service-account`.

## Preparazione

### Abilitare le API

Nei progetti DEV e PROD con fatturazione attiva, abilitare le API necessarie.
In particolare, in PROD abilitare:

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

1. Aprire [Account di servizio](https://console.cloud.google.com/iam-admin/serviceaccounts).
2. Se non esistono gia, creare `hello-deploy` nel progetto DEV e
   `hello-build` e `hello-runtime` nel progetto PROD tramite **Crea account di
   servizio**. Non assegnare ruoli a `hello-runtime`: questa funzione non
   accede ad altre risorse Google Cloud.
3. Nell'elenco degli account, cliccare l'indirizzo email di `hello-runtime`.
4. Aprire la scheda **Autorizzazioni** o **Entita con accesso** e, nella
   sezione delle entita con accesso all'account, cliccare **Concedi accesso**.
5. Inserire `hello-deploy@test-518415.iam.gserviceaccount.com` come entita.
6. Selezionare **Utente account di servizio** (`roles/iam.serviceAccountUser`)
   e salvare. Il ruolo e assegnato a `hello-deploy` sulla sola risorsa
   `hello-runtime`.
7. Ripetere i passaggi 3-6 aprendo **`hello-build`** anziche `hello-runtime`:
   concedere a `hello-deploy` lo stesso ruolo sull'account `hello-build`.
   In questo modo `hello-deploy` puo avviare la build usando `hello-build`,
   non il contrario.

Se non e possibile concedere l'accesso, chiedere a un amministratore di
verificare i permessi sulla policy dell'account, incluso
`iam.serviceAccounts.setIamPolicy`.

### Ruoli del service account di deploy

Per concedere ruoli al service account del trigger dalla console:

1. Aprire [IAM](https://console.cloud.google.com/iam-admin/iam) e selezionare
   il progetto PROD per i ruoli di deploy.
2. Cliccare **Concedi accesso**, inserire
   `hello-deploy@test-518415.iam.gserviceaccount.com` e scegliere i ruoli.
   Il ruolo per scrivere i log della build del trigger va assegnato anche
   nel progetto DEV.

In particolare, per concedere a `hello-deploy` di DEV il ruolo
`roles/cloudfunctions.developer` in PROD:

1. Aprire [IAM del progetto PROD](https://console.cloud.google.com/iam-admin/iam?project=prod-518415).
2. Cliccare **Concedi accesso** e inserire
   `hello-deploy@test-518415.iam.gserviceaccount.com` in **Nuove entita**.
3. Selezionare **Cloud Functions Developer** e salvare. Attendere la
   propagazione prima di riavviare il trigger.

Tra i ruoli documentati da Google per il deploy di funzioni ci sono quelli
seguenti. Sono ruoli predefiniti, alcuni ampi, e non rappresentano
necessariamente il minimo o un elenco completo per il deploy.

| Ruolo | Utilizzo |
| --- | --- |
| `roles/cloudfunctions.developer` | Creare e aggiornare la funzione. |
| roles/cloudfunctions.admin                                 |                                  |
| `roles/run.admin` | Gestire il servizio Cloud Run associato. |
| `roles/logging.logWriter` | Scrivere i log della build. |

Per ridurre i privilegi, valutare gli ambiti e i permessi effettivamente
necessari; un set minimo non e stato verificato per questo progetto.
Un deploy e riuscito senza assegnare `roles/storage.admin` a `hello-deploy`:
non assegnarlo automaticamente. La build del trigger potrebbe comunque
richiedere la lettura del bucket sorgente; valutare
`roles/storage.objectViewer` sul bucket interessato se necessario.

L'assegnazione di `roles/iam.serviceAccountUser` a `hello-deploy` su
`hello-runtime`, descritta sopra, e separata dai ruoli sul progetto.

### Alternativa PowerShell

Per abilitare le API e creare gli account da PowerShell, verificare gli ID dei
progetti ed eseguire i comandi seguenti. Se gli account esistono gia, non
eseguire nuovamente i comandi di creazione:

```powershell
$DevProjectId = "test-518415"
$ProdProjectId = "prod-518415"
$Region = "europe-west1"
$DeploySA = "hello-deploy@$DevProjectId.iam.gserviceaccount.com"
$RuntimeSA = "hello-runtime@$ProdProjectId.iam.gserviceaccount.com"
$BuildSA = "hello-build@$ProdProjectId.iam.gserviceaccount.com"

gcloud services enable cloudbuild.googleapis.com logging.googleapis.com --project=$DevProjectId
gcloud services enable cloudbuild.googleapis.com cloudfunctions.googleapis.com run.googleapis.com cloudresourcemanager.googleapis.com artifactregistry.googleapis.com logging.googleapis.com storage.googleapis.com --project=$ProdProjectId
gcloud iam service-accounts create hello-deploy --project=$DevProjectId
gcloud iam service-accounts create hello-build --project=$ProdProjectId
gcloud iam service-accounts create hello-runtime --project=$ProdProjectId
```

Per assegnare da PowerShell i ruoli elencati sopra e autorizzare
`hello-deploy` a usare `hello-runtime` e `hello-build`:

```powershell
$Roles = @(
  "roles/cloudfunctions.developer",
  "roles/run.admin"
)
foreach ($Role in $Roles) {
  gcloud projects add-iam-policy-binding $ProdProjectId --member="serviceAccount:$DeploySA" --role=$Role
}
gcloud projects add-iam-policy-binding $DevProjectId --member="serviceAccount:$DeploySA" --role=roles/logging.logWriter
gcloud iam service-accounts add-iam-policy-binding $RuntimeSA --project=$ProdProjectId --member="serviceAccount:$DeploySA" --role=roles/iam.serviceAccountUser
gcloud iam service-accounts add-iam-policy-binding $BuildSA --project=$ProdProjectId --member="serviceAccount:$DeploySA" --role=roles/iam.serviceAccountUser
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

`cloudbuild.yml` configura esplicitamente `hello-build` di PROD per questa
build con `--build-service-account`, anziche usare l'account predefinito.

#### Ruoli del service account di build

Google documenta i seguenti ruoli per `hello-build`:

| Ruolo | Ambito | Utilizzo |
| --- | --- | --- |
| `roles/logging.logWriter` | Progetto PROD | Scrivere i log della build. |
| `roles/storage.objectViewer` | Bucket dei sorgenti interessati in PROD | Leggere i sorgenti della funzione. |
| `roles/artifactregistry.writer` | Repository delle immagini interessati in PROD | Pubblicare l'immagine della funzione. |

Per i bucket e i repository necessari nella configurazione predefinita, vedere
la [guida Google alla configurazione del service account di build](https://cloud.google.com/functions/docs/building#provide_a_service_account_for_building_functions).
Verificare inoltre gli eventuali permessi di utilizzo dell'account e dei
service agent richiesti dal progetto. Non e stato verificato che questi ruoli
siano gia assegnati o sufficienti per il deploy nel progetto.

Separare gli account permette di limitare i rispettivi ruoli; tuttavia,
`hello-deploy` puo avviare build come `hello-build`, quindi la separazione non
costituisce da sola un confine di sicurezza completo.

## Creare ed eseguire il trigger

1. Pubblicare i file nel repository Git e collegare il repository a Cloud Build.
2. Aprire [Trigger Cloud Build](https://console.cloud.google.com/cloud-build/triggers)
   e creare un trigger nel progetto DEV.
3. Scegliere regione, evento e branch del repository. Usare la stessa regione
   della funzione: il valore predefinito di `_REGION` e `europe-west1`.
4. Come configurazione selezionare **File di configurazione Cloud Build** e
   indicare `cloudbuild.yml` nella radice del repository.
5. Selezionare `hello-deploy` come service account del trigger. Se necessario,
   sovrascrivere `_TARGET_PROJECT_ID`, `_REGION` o `_RUNTIME_SA` nelle
   sostituzioni del trigger.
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

## Deploy su PROD con trigger su DEV

In questo scenario il repository e il trigger sono collegati al progetto DEV,
mentre la funzione, la build interna e la relativa immagine risiedono nel
progetto PROD:

1. Il trigger in DEV avvia la build con `hello-deploy` del progetto DEV.
2. `hello-deploy` avvia il deploy nel progetto PROD.
3. La build interna in PROD usa `hello-build` del progetto PROD.
4. La funzione in PROD viene eseguita come `hello-runtime` del progetto PROD.

Il valore automatico `$PROJECT_ID` identifica **DEV**, cioe il progetto della
build del trigger. Il file `cloudbuild.yml` usa invece `_TARGET_PROJECT_ID`,
impostato a `prod-518415`, per il deploy e gli account di PROD.

### Prerequisiti e autorizzazioni

1. Collegare il repository a Cloud Build nel progetto DEV e abilitare le API
   necessarie in DEV e PROD. In PROD abilitare almeno Cloud Functions, Cloud
   Run, Cloud Build, Cloud Storage, Artifact Registry, Cloud Logging e Cloud
   Resource Manager.
2. Creare o utilizzare `hello-deploy@DEV_PROJECT_ID.iam.gserviceaccount.com`
   nel progetto DEV. Chi configura il trigger deve poter usare questo account.
3. Creare `hello-build` e `hello-runtime` nel progetto PROD.
4. Concedere a `hello-deploy` di DEV i permessi di deploy necessari **nel
   progetto PROD**. I ruoli della sezione precedente sono un riferimento,
   non un set minimo verificato; limitare gli ambiti dove possibile.
5. Sulle risorse `hello-build` e `hello-runtime` di PROD, concedere a
   `hello-deploy` di DEV il ruolo `roles/iam.serviceAccountUser`. Per ciascun
   account, aprire **Account di servizio → account PROD → Entita con accesso →
   Concedi accesso**, inserire l'email di `hello-deploy` di DEV e salvare.
6. Concedere a `hello-build` di PROD accesso ai sorgenti della funzione in
   Cloud Storage, scrittura dei log e pubblicazione dell'immagine nel
   repository Artifact Registry di PROD. Per i ruoli e gli ambiti vedere la
   [guida Google alla build con account personalizzato](https://cloud.google.com/functions/docs/building#provide_a_service_account_for_building_functions).
   Verificare anche i permessi dei service agent e le eventuali policy
   organizzative.

In DEV creare un trigger che punti a `cloudbuild.yml`, selezionare `hello-deploy`
di DEV e scegliere un branch o tag autorizzato per PROD. Valutare
un'approvazione prima della build e proteggere il codice e la configurazione
del trigger: chi puo modificarli puo influenzare il deploy in produzione.
Pubblicare le modifiche nel repository prima di avviare il trigger. Un trigger
DEV esistente che usa questo file effettuera il deploy in PROD dopo
l'aggiornamento della revisione eseguita.

I log della build del trigger sono in DEV; i log della build interna e la
funzione distribuita sono in PROD. Per verificare la funzione, seguire la
sezione successiva usando l'ID del progetto PROD e concedendo all'identita
chiamante l'accesso al servizio PROD. Questa configurazione cross-project non
e stata verificata con un deploy.

## Verifica della funzione

La funzione non consente invocazioni anonime. Concedere `roles/run.invoker`
sul servizio Cloud Run `hello-world` all'identità che deve invocarla.
Ad esempio, un utente autorizzato può ottenere l'URL e invocarla con:

```powershell
$ProjectId = "prod-518415"
$Region = "europe-west1"
$Url = gcloud functions describe hello-world --gen2 --region=$Region --project=$ProjectId --format="value(serviceConfig.uri)"
$Token = gcloud auth print-identity-token
Invoke-RestMethod -Uri $Url -Headers @{ Authorization = "Bearer $Token" }
```

Se necessario, modificare il progetto e la regione. La risposta attesa e
`Hello World!`. Il comando richiede un'identita `gcloud` autenticata, autorizzata
a leggere la configurazione della funzione e a invocare il servizio.

## Risoluzione dei problemi

- **`SERVICE_DISABLED` per `cloudfunctions.googleapis.com`:** abilitare Cloud
  Functions API nel progetto di destinazione. Per PROD, aprire la
  [pagina dell'API in `prod-518415`](https://console.cloud.google.com/apis/library/cloudfunctions.googleapis.com?project=prod-518415)
  e cliccare **Abilita**. Attendere qualche minuto e riavviare il trigger.
  L'attivazione richiede `serviceusage.services.enable` a chi la esegue, non
  necessariamente a `hello-deploy`.
- **`SERVICE_DISABLED` per `cloudresourcemanager.googleapis.com`:** abilitare
  Cloud Resource Manager API, attendere e riprovare.
- **`cloudfunctions.functions.get` negato in PROD:** concedere a
  `hello-deploy` di DEV il ruolo `roles/cloudfunctions.developer` nel progetto
  PROD, come descritto nella sezione sui ruoli di deploy.
- **API Cloud Run, Cloud Build o Artifact Registry non abilitate in PROD:**
  abilitare [Cloud Run Admin API](https://console.cloud.google.com/apis/library/run.googleapis.com?project=prod-518415),
  [Cloud Build API](https://console.cloud.google.com/apis/library/cloudbuild.googleapis.com?project=prod-518415)
  e [Artifact Registry API](https://console.cloud.google.com/apis/library/artifactregistry.googleapis.com?project=prod-518415).
  Attendere la propagazione e riavviare il trigger. L'abilitazione richiede
  `serviceusage.services.enable` a chi la esegue.
- **Avviso che suggerisce `roles/storage.admin`:** e un ruolo ampio sul
  progetto. Un deploy e riuscito senza assegnarlo a `hello-deploy`; verificare
  eventuali errori di accesso prima di concedere autorizzazioni aggiuntive.
- **`iam.serviceAccounts.actAs` negato:** controllare sul log quale account
  richiede l'autorizzazione e chi la deve ricevere. Se l'account indicato e
  `hello-build`, concedere a `hello-deploy` il ruolo
  `roles/iam.serviceAccountUser` sulla risorsa `hello-build`. Se il log cita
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
