# Dober dan

Slovene learning app for two people. Source and images:
[orazefabian/lang-learn-app](https://github.com/orazefabian/lang-learn-app).

| Component | Image | Notes |
|-----------|-------|-------|
| `webservice` | `ghcr.io/orazefabian/lang-learn-app/app` | Next.js. Runs migrations at boot and the weekly digest in-process. |
| `postgresdb` | `postgres:18.7-alpine` | Her whole learning history. Major upgrades: see below. |
| `piper` | `ghcr.io/orazefabian/lang-learn-app/piper` | Slovene TTS. Voice baked into the image. |
| `whisper` | `ghcr.io/orazefabian/lang-learn-app/whisper` | Slovene ASR. Model downloaded to a PVC on first start. |

Ingress: `dober-dan.halo.fabseit.net`.

## Secrets

Two, neither in git:

```bash
kubectl -n halo create secret generic dober-dan-db-secret \
  --from-literal=POSTGRES_USER=slo \
  --from-literal=POSTGRES_DB=dober_dan \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -base64 32)"

kubectl -n halo create secret generic dober-dan-secret \
  --from-literal=DATABASE_URL="postgres://slo:<that-password>@postgres-dober-dan:5432/dober_dan" \
  --from-literal=SESSION_SECRET="$(openssl rand -base64 48)"
```

`dober-dan-secret` optionally also takes:

- `ANTHROPIC_API_KEY` — the teacher's draft-generation tools. Absent, those
  screens are simply not there.
- `SMTP_URL` and `DIGEST_EMAIL_TO` — emails the weekly digest. Absent, it waits
  in the app.

The deployment carries `reloader.stakater.com/auto`, so adding either later
restarts the pod on its own.

## First run

There is no signup, by design. Create the two accounts once the pod is up:

```bash
kubectl -n halo exec deploy/dober-dan -- env \
  LEARNER_EMAIL=... LEARNER_NAME=... \
  TEACHER_EMAIL=... TEACHER_NAME=... \
  node scripts/seed-users.mjs
```

Passwords are generated and printed once if not supplied. The addresses need a
dotted domain — `fabian@local` is not a valid email address and the script will
refuse it.

Then import the deck and curriculum:

```bash
# Everything lands as draft, pending review in the teacher area.
# Add --activate to skip that and put it straight in her deck.
kubectl -n halo exec deploy/dober-dan -- node scripts/dist/seed-content.mjs
kubectl -n halo exec deploy/dober-dan -- node scripts/dist/generate-cards.mjs

# Generated speech for everything active. Needs Piper up, writes to the media
# volume, so it has to run in the cluster rather than from a laptop.
kubectl -n halo exec deploy/dober-dan -- node scripts/dist/generate-audio.mjs
```

## Updating

Tag a release in the app repo and Renovate opens the PR here:

```bash
git tag v0.2.0 && git push origin v0.2.0
```

Three Renovate groups, so an app release is one PR and the speech images are
another: `dober-dan`, `dober-dan-postgres`, `dober-dan-speech`.

Migrations run at boot and are idempotent, so a version bump is just the image
tag. There is no separate migration step.

## Notes

- **Whisper is the expensive one.** `WHISPER_MODEL: medium` on the app and the
  whisper deployment. `small` was tried first and rejected: fed clean synthetic
  Slovene it returned "Mi dva dreva domal" for *Midva greva domov* and "Kvala
  li pa" for *Hvala lepa*. The transcript is shown to her as "verstanden als:
  …", so a wrong one reads as her mistake. `medium` costs ~2 GB resident and
  appreciably longer per phrase on ARM cores; drop back to `small` in both
  places if the node cannot spare it.
- **Both speech services are optional at runtime.** Scale either to zero and
  the app keeps working: no TTS means listening exercises disappear, no ASR
  means speaking falls back to self-assessment. `/api/ready` reports them but
  never fails on them.
- **Two volumes matter.** `pg-dober-dan-data` and `dober-dan-media`, both on
  all three backup schedules. The media volume holds recordings of family
  voices, which is the only part of this that cannot be regenerated. The
  Whisper model PVC is deliberately not backed up — it is a download.

## Postgres major upgrade

A tag bump across a major (e.g. 18 → 19) does not work: the new server refuses
the old data directory. Renovate's major PR is the reminder, not the change.
Done 17 → 18 on 2026-11-29 this way:

1. Block ArgoCD auto-sync for this app only: a `deny` sync window on the
   `default` AppProject with `applications: [dober-dan]`, `manualSync: true`.
   (Editing the Application's syncPolicy does not stick; the ApplicationSet
   rewrites it.)
2. Scale `dober-dan` to 0 first (it runs migrations at boot, so it must not
   start against an empty new cluster), then `postgres-dober-dan` to 0.
3. Longhorn snapshot + backup of `pg-dober-dan-data`. Record row counts per
   table.
4. Start the old Postgres alone, `pg_dumpall --clean --if-exists` to a file on
   the volume (next to the data dir), copy it off the pod and compare sha256.
5. Point the Deployment at the new image and a **new** `PGDATA`
   (`.../data/pg<major>`); the entrypoint initdbs it empty. The old directory
   stays untouched for rollback.
6. `kubectl cp` the dump in (not `exec -i` with stdin redirection: that
   silently produced a 0-byte file) and `psql -d postgres -f dump.sql`. The
   only expected errors are `role "slo" already exists` and `current user
   cannot be dropped`. Compare row counts.
7. Remove the sync window, sync, check the app.
8. After a few days: delete the old data directory, the dump file and the
   snapshot.

Rollback before step 8: revert the image/PGDATA change. The old cluster is
still in its directory.

