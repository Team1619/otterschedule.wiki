If nobody can open Admin any more (the admins left the team, an admin removed the last other
one, or a new install has none yet), someone with access to the server makes an admin from
the command line. Nothing in the app can do this, so a lost admin can never be "claimed" by
whoever signs in first.

## Make someone an admin

On the server, in the folder with `compose.yaml`:

```bash
docker compose exec app npx tsx scripts/make-admin.ts pat.example@example.org
```

The address must be on one of the team's domains (`ROSTER_EMAIL_DOMAIN`).

- **Someone already in the app** becomes an admin. If they were deactivated or waiting for
  approval, they are let in too.
- **Anyone else** is added as a volunteer admin, so they can sign in. Add `--name`:

  ```bash
  docker compose exec app npx tsx scripts/make-admin.ts pat.example@example.org --name "Pat Example"
  ```

  They go through onboarding on first sign-in like everyone else, and can then make the
  right people admins on **Admin → Admins**.

Each change is recorded in the audit log, with no signed-in person as its author.

## Take admin away

```bash
docker compose exec app npx tsx scripts/make-admin.ts pat.example@example.org --remove
```

## Admins from the server's settings

People listed in `ADMIN_EMAILS` in `.env` are always admins, whatever the app says. That is
the simplest way to make sure the team never loses its admin: put the email of whoever runs
the server there, then `docker compose up -d`. Remove them from `ADMIN_EMAILS` to take that
away; the app cannot.

## Signing in at all

An admin still needs a way to sign in. If no sign-in provider works (a client secret expired,
or `BETTER_AUTH_SECRET` changed so the saved secrets cannot be read), put one in `.env`: Google
with `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, or one OpenID Connect provider with the
`OIDC_*` settings (see [Configuration](Configuration#sign-in)). Then fix the saved providers on Admin →
Sign-in.
