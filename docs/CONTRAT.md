# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (String) |
| Clé S3 d'un fichier | `<job_id>/<nom_du_fichier>` |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b8c1e-9a47-4d6e-b1c2-7e5a0d9f4a11",
  "bucket": "uploads",
  "key": "3f2b8c1e-9a47-4d6e-b1c2-7e5a0d9f4a11/rapport.txt",
  "filename": "rapport.txt"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition (UUID v4) |
| `status` | S | API puis worker | valeurs possibles : `PENDING`, `DONE`, `FAILED` |
| `filename` | S | API | nom du fichier d'origine |
| `created_at` | S | API | date ISO 8601 UTC |
| `lines` | N | worker | nombre de lignes, présent si `DONE` |
| `words` | N | worker | nombre de mots, présent si `DONE` |
| `bytes` | N | worker | taille en octets, présent si `DONE` |
| `sha256` | S | worker | empreinte hexadécimale, présent si `DONE` |
| `error` | S | worker | motif de l'échec, présent si `FAILED` |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` | `202` `{"job_id": "..."}` · `400` si `file` absent ou vide · `503` si Floci injoignable |
| `GET /status/<job_id>` | | `200` item DynamoDB complet · `404` `{"error": "job not found"}` |
| `GET /healthz` | | `200` `{"status": "ok"}` si Floci et le bucket répondent · `503` sinon |
| `GET /metrics` | | `200` format texte Prometheus |

Ordre dans `POST /upload` : ① S3 `put_object` → ② DynamoDB `PENDING` → ③ SQS `send_message`, puis réponse `202`.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | écrire l'item `DONE` (stats + sha256), puis `delete_message` |
| Fichier S3 absent | écrire l'item `FAILED` avec `error`, puis `delete_message` (pas de retry : inutile) |
| Message illisible | ne pas supprimer le message ; SQS le redélivre, et après 3 réceptions il part en `jobs-dlq` |

Le worker ne doit jamais planter : toute exception est capturée et comptée dans `jobs_failed_total`.

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total` (counter) · `http_requests_total{route,code}` (counter) · `upload_bytes` (histogram) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total` (counter) · `jobs_failed_total` (counter) · `job_processing_seconds` (histogram) |

Noms de services compose/Swarm : `api` et `worker` (Prometheus découvre `tasks.api` et `tasks.worker` en Swarm).

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |

**Secrets** : `aws_access_key_id` et `aws_secret_access_key` (Docker secrets, valeurs factices pour Floci). Lecture dans `/run/secrets/<nom>`. S'ils sont absents (mode compose), les services se rabattent sur les variables d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`, avec la valeur `test` par défaut.
