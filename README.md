# Build e deploy di Hello World

Il trigger Cloud Build crea l'immagine Docker di `hello-world`, la pubblica in
Artifact Registry nel progetto PROD e poi la distribuisce come servizio Cloud
Run privato.

## Flusso

1. Il trigger nel progetto DEV esegue `cloudbuild.yml` come
   `hello-deploy@test-518415.iam.gserviceaccount.com`.
2. Cloud Build crea un'immagine con tag univoco basato su `$BUILD_ID` e la
   pubblica in `europe-west1-docker.pkg.dev/prod-518415/cloud-run/hello-world`.
3. `gcloud run deploy` distribuisce quell'immagine in PROD come servizio
   `hello-world`, usando `hello-runtime` e disabilitando l'accesso anonimo.

| File | Scopo |
| --- | --- |
| `cloudbuild.yml` | Esegue nell'ordine build, push e deploy su Cloud Run. |
| `hello-world/Dockerfile` | Crea il container Python 3.13 per Functions Framework. |
| `hello-world/main.py` | Implementa l'endpoint HTTP `hello_world`. |
| `hello-world/requirements.txt` | Definisce Functions Framework. |

Le sostituzioni `_TARGET_PROJECT_ID`, `_REGION`, `_AR_REPOSITORY` e
`_RUNTIME_SA` configurano il progetto, la regione, il repository Docker e
l'account runtime. `$BUILD_ID` è fornito da Cloud Build.

## Prerequisiti

Abilitare le API nel progetto DEV:

- Cloud Build API
- Cloud Logging API

Abilitare nel progetto PROD:

- Cloud Run Admin API
- Artifact Registry API

Creare il repository Docker in Artifact Registry se non esiste:

```powershell
gcloud artifacts repositories create cloud-run `
  --repository-format=docker `
  --location=europe-west1 `
  --project=prod-518415
```

Creare o verificare gli account di servizio `hello-deploy` nel progetto DEV e
`hello-runtime` nel progetto PROD. Il trigger deve essere configurato per
eseguire la build come `hello-deploy`.

## Autorizzazioni

Concedere a `hello-deploy` nel progetto PROD il ruolo `roles/run.admin`.
Concedergli inoltre:

- `roles/artifactregistry.writer` sul repository `cloud-run` in PROD;
- `roles/iam.serviceAccountUser` sull'account `hello-runtime` in PROD;
- `roles/logging.logWriter` nel progetto DEV.

Chi configura il trigger deve poter usare `hello-deploy`. Limitare i ruoli
all'ambito minimo consentito dalla configurazione IAM dell'organizzazione.

## Configurare il trigger

1. Collegare il repository sorgente a Cloud Build nel progetto DEV.
2. Creare un trigger per il branch o tag desiderato, selezionando
   `cloudbuild.yml` come file di configurazione.
3. Impostare `hello-deploy@test-518415.iam.gserviceaccount.com` come service
   account del trigger.
4. Pubblicare le modifiche nel repository prima di avviare il trigger: Cloud
   Build usa i file della revisione Git selezionata.

La configurazione predefinita pubblica in `prod-518415`, regione
`europe-west1`. Verificare le sostituzioni del trigger prima di distribuire in
produzione.

## Verifica

Per ottenere l'URL del servizio e invocarlo da PowerShell con un'identità
autenticata e autorizzata:

```powershell
$ProjectId = "prod-518415"
$Region = "europe-west1"
$Url = gcloud run services describe hello-world --project=$ProjectId --region=$Region --format="value(status.url)"
$Token = gcloud auth print-identity-token
Invoke-RestMethod -Uri $Url -Headers @{ Authorization = "Bearer $Token" }
```

La risposta attesa è `Hello World!`. Il servizio non è accessibile in modo
anonimo; concedere `roles/run.invoker` alle identità che devono chiamarlo.

I log del trigger sono nel progetto DEV. Lo stato del servizio Cloud Run e i
log del container sono nel progetto PROD.
