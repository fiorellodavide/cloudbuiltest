# Hello World con Cloud Build

Una funzione HTTP privata Python 3.13 di seconda generazione, distribuita da un trigger
Cloud Build. Il trigger e la funzione usano service account distinti.

## Preparazione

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

### Alternativa PowerShell

Per abilitare le API e creare gli account da PowerShell, sostituire l'ID del
progetto ed eseguire i comandi seguenti. Se gli account esistono gia, non
eseguire nuovamente i comandi di creazione:

```powershell
$ProjectId = "PROJECT_ID"
$Region = "europe-west1"
$DeploySA = "hello-deploy@$ProjectId.iam.gserviceaccount.com"
$RuntimeSA = "hello-runtime@$ProjectId.iam.gserviceaccount.com"

gcloud services enable cloudbuild.googleapis.com cloudfunctions.googleapis.com run.googleapis.com artifactregistry.googleapis.com logging.googleapis.com --project=$ProjectId
gcloud iam service-accounts create hello-deploy --project=$ProjectId
gcloud iam service-accounts create hello-runtime --project=$ProjectId
```

Il service account `hello-runtime` non richiede ruoli aggiuntivi per questa
funzione. Per il service account del trigger, Google documenta i seguenti ruoli
per il deploy di funzioni. Sono ruoli predefiniti e non necessariamente il set
minimo di permessi:

```powershell
$Roles = @(
  "roles/cloudfunctions.developer",
  "roles/run.admin",
  "roles/storage.admin",
  "roles/artifactregistry.writer",
  "roles/logging.logWriter",
  "roles/cloudbuild.builds.editor"
)
foreach ($Role in $Roles) {
  gcloud projects add-iam-policy-binding $ProjectId --member="serviceAccount:$DeploySA" --role=$Role
}
gcloud iam service-accounts add-iam-policy-binding $RuntimeSA --project=$ProjectId --member="serviceAccount:$DeploySA" --role=roles/iam.serviceAccountUser
```

Limitare i ruoli e il loro ambito alle risorse necessarie quando possibile.
Chi crea o modifica il trigger deve disporre dei permessi Cloud Build appropriati
e di `roles/iam.serviceAccountUser` su `hello-deploy`.

Il deploy avvia anche una **build interna** della funzione, che per default
usa il service account Cloud Build predefinito del progetto, non necessariamente
`hello-deploy`. Deve avere i permessi per leggere i sorgenti, scrivere i log e
pubblicare l'immagine. Per usare un account dedicato anche per questa build,
consultare la [configurazione del service account di build](https://cloud.google.com/functions/docs/building#provide_a_service_account_for_building_functions).

## Trigger

Collegare il repository a Cloud Build e creare un trigger nella regione scelta:

- Selezionare `cloudbuild.yml` come file di configurazione.
- Selezionare `hello-deploy` come service account del trigger.
- Se necessario, sovrascrivere `_REGION` e `_RUNTIME_SA` nelle sostituzioni
  del trigger. La regione del trigger deve coincidere con quella della funzione.
- Eseguire il trigger dopo aver pubblicato questi file nel repository collegato.

La funzione non consente invocazioni anonime. Concedere `roles/run.invoker`
sul servizio Cloud Run `hello-world` all'identità che deve invocarla.
Ad esempio, un utente autorizzato può ottenere l'URL e invocarla con:

```powershell
$Url = gcloud functions describe hello-world --gen2 --region=$Region --project=$ProjectId --format="value(serviceConfig.uri)"
$Token = gcloud auth print-identity-token
Invoke-RestMethod -Uri $Url -Headers @{ Authorization = "Bearer $Token" }
```

Fonti: [deploy di funzioni con Cloud Build](https://cloud.google.com/build/docs/deploying-builds/deploy-functions),
[service account personalizzati](https://cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts).
