# 📜 Contrat d'interface — v1

Source de vérité partagée par l'API, le worker, la plateforme et la CI. À remplir ensemble en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 » (template 📜 Contrat d'interface). Toute modification ultérieure passe par une PR relue par les rôles concernés.

Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` (délai de visibilité : 60 s) |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount` = 3 |
| Table DynamoDB | `results`, clé de partition `job_id` (S) |
| Clé S3 d'un fichier | `<job_id>/<filename>` (nom d'origine nettoyé) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2a9c1e-5b7d-4e8a-9c21-7d4e5f6a8b90",
  "bucket": "uploads",
  "key": "3f2a9c1e-5b7d-4e8a-9c21-7d4e5f6a8b90/rapport.txt",
  "filename": "rapport.txt",
  "uploaded_at": "2026-12-14T09:12:03Z"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition, UUID v4 |
| `status` | S | API puis worker | valeurs possibles : `PENDING`, `DONE`, `FAILED` |
| `filename` | S | API | nom d'origine nettoyé |
| `s3_key` | S | API | clé S3 du fichier |
| `uploaded_at` | S | API | ISO 8601 UTC |
| `processed_at` | S | Worker | ISO 8601 UTC |
| `lines` | N | Worker | nombre de lignes |
| `words` | N | Worker | mots séparés par des espaces |
| `bytes` | N | Worker | taille en octets |
| `sha256` | S | Worker | 64 caractères hexadécimaux, calculé sur les octets stockés dans S3 |
| `suspect` | BOOL | Worker | `true` si `words` < `SUSPECT_WORDS_THRESHOLD` |
| `error` | S | Worker | motif de l'échec, présent seulement si `FAILED` |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` | `202` `{"job_id": "<uuid4>", "status": "PENDING"}` ; `400` fichier absent ou vide ; `413` plus de 10 Mo ; `503` S3, SQS ou DynamoDB injoignable. Ordre interne : S3, puis DynamoDB `PENDING`, puis SQS |
| `GET /status/<job_id>` | — | `200` `{job_id, status, filename, uploaded_at, processed_at, lines, words, bytes, sha256, suspect, error}` (résultats à `null` tant que `PENDING`) ; `404` `job_id` inconnu |
| `GET /healthz` | — | `200` `{"status": "ok"}` ; `503` si Floci est injoignable |
| `GET /metrics` | — | `200` format texte Prometheus |

## Gestion des erreurs du worker

Le worker ne doit jamais planter : toute exception est attrapée et traitée selon ce tableau.

| Cas | Décision |
|---|---|
| Succès | Écrit lignes, mots, octets, SHA-256, `suspect`, `processed_at`, passe `status` à `DONE`, puis `delete_message` |
| Fichier S3 absent | `status` = `FAILED`, `error` = `s3_object_missing`, puis `delete_message` (pas de nouvelle tentative : le résultat est définitif) |
| Message illisible (JSON invalide ou `job_id` manquant) | Journalise l'erreur et ne supprime pas le message : SQS le renvoie, puis le place en DLQ après 3 réceptions |
| Fichier non UTF-8 | Décodage tolérant (`errors="replace"`) : le fichier est traité normalement, jamais d'échec pour cette raison |
| Message rejoué sur un job déjà `DONE` | Ne recalcule rien, supprime le message |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total`, `http_requests_total{route,code}`, `upload_bytes` |
| Worker | 9100 (`/metrics`) | `jobs_processed_total`, `jobs_failed_total`, `job_processing_seconds` |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_REGION` | `us-east-1` |
| `S3_BUCKET` | `uploads` |
| `SQS_QUEUE_NAME` | `jobs` |
| `SQS_DLQ_NAME` | `jobs-dlq` |
| `DDB_TABLE` | `results` |
| `PORT` (API) | `8000` |
| `METRICS_PORT` (worker) | `9100` |
| `MAX_UPLOAD_BYTES` | `10485760` |
| `SUSPECT_WORDS_THRESHOLD` | `100` |
| `LOG_LEVEL` | `info` |

Secrets : `aws_access_key_id` et `aws_secret_access_key` (API et worker), lus dans `/run/secrets/<nom>` en mode Swarm. Si un secret est absent (mode `docker compose`, où les Docker secrets n'existent pas) : le service retombe sur les variables `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY`, valeur `test` (Floci accepte n'importe quels identifiants). Si aucune des deux sources n'existe : le service s'arrête avec le code 1 et un message d'erreur explicite.
