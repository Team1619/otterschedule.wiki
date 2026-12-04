An OtterSchedule instance serves one team. It is set up in five places:

| What | Where | Who changes it |
| --- | --- | --- |
| Sign-in domain, secrets, the first admins | `.env` next to `compose.yaml` | whoever runs the server |
| Sign-in providers and their buttons | Admin → Sign-in | admins |
| Team number, name and brand color; the planners' Slack webhook; reminders on or off; who is an admin | Admin in the app; `.env` gives the starting values | admins |
| The season: dates, rules, subteams, shift templates, special dates | a season config file, loaded once with `setup-season`, then edited in the app | planners |
| People, their subteams and roles | the roster CSV: first import on the command line, later ones in the app | planners |

## Environment variables

Production reads `.env` next to `compose.yaml`; start from `.env.production.example`.
Development reads `.env` in the checkout; start from `.env.example`.

| Variable | Required | Notes |
| --- | --- | --- |
| `OTTERSCHEDULE_VERSION` | no | Image tag to run, e.g. `0.1.0`. Default `latest`. Pin a version in production |
| `APP_BIND`, `APP_PORT` | no | Where the app listens on the server. Default `127.0.0.1` and `3000` |
| `POSTGRES_PASSWORD` | yes | `openssl rand -base64 32` |
| `BETTER_AUTH_URL` | yes | The public address, e.g. `https://schedule.example.org` |
| `BETTER_AUTH_SECRET` | yes | `openssl rand -base64 32`. Changing it signs everyone out |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | no | Google sign-in from the server, until an admin sets up sign-in in the app (see below) |
| `OIDC_ID`, `OIDC_LABEL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_DISCOVERY_URL`, `OIDC_TRUST_EMAILS` | no | One OpenID Connect provider from the server, for teams without Google, the same way (see below) |
| `ROSTER_EMAIL_DOMAIN` | yes | Your team's email domain, e.g. `example.org`, or several separated by commas: `team1619.org, up-a-creek.org`. Roster emails must be on one of them, and only verified addresses on them sign in. The sign-in page names them all |
| `ADMIN_EMAILS` | for the first admin | Comma-separated emails of people who are always admins. Set at least one on a new install; the app cannot remove them |
| `SLACK_WEBHOOK_PLANNERS` | no | Incoming webhook for the planners' channel, until an admin sets one on Admin → Notifications. Blank turns planner alerts off |
| `REMINDERS` | no | `off` stops the Slack reminders whatever Admin → Notifications says. Any other value, or none, lets admins turn them on or off |
| `TEAM_NUMBER`, `TEAM_NAME`, `TEAM_COLOR` | no | Starting values for Admin → Team. The number is optional; the color is `#rrggbb` |
| `DEV_LOGIN` | dev only | `true` shows the "pick a fake user" buttons. `compose.yaml` never passes it to the app, and a server that gets it with `NODE_ENV=production` exits at startup |
| `DATABASE_URL` | dev only | Set by `compose.yaml` in production. In development it points at the Compose database on `localhost:5433` |
| `COMPOSE_FILE` | dev only | `.env.example` sets it to `compose.dev.yaml`, so plain `docker compose` runs the dev stack |

## Sign-in

People sign in with their team account, through Google or any OpenID Connect provider
(Microsoft Entra ID, Okta, Keycloak, Authentik and others). No passwords. Whatever the
provider, only verified addresses on one of the `ROSTER_EMAIL_DOMAIN` domains that belong to an active person on
the roster get in; anyone else is told to ask a planner.

Admins set providers up on **Admin → Sign-in**: the button's label, icon and style, the order
of the buttons, and whether each shows. Each provider shows its callback URL to register with
the provider, `https://schedule.example.org/api/auth/callback/<ID>`. Changes apply at once.
Client secrets are encrypted with `BETTER_AUTH_SECRET`; if that changes, enter them again.

**Google:**

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project (or use
   your team's), then configure the OAuth consent screen. "Internal" limits it to your
   Workspace organization, which is what you want when all your domains are in one
   organization. If your domains are in separate Google Workspace organizations, choose
   "External": the app still only lets in verified addresses on your domains.
2. Create an OAuth client ID of type **Web application**, with the authorized redirect URI
   `https://schedule.example.org/api/auth/callback/google` (your own hostname).
3. On Admin → Sign-in, add Google with the client ID and secret.

**The first sign-in.** On a new install nobody can sign in until there is a provider, so put
one in `.env` and run `docker compose up -d`: Google with `GOOGLE_CLIENT_ID` and
`GOOGLE_CLIENT_SECRET`, or one OpenID Connect provider with `OIDC_ID` (its callback is
`…/api/auth/callback/<OIDC_ID>`), `OIDC_LABEL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`,
`OIDC_DISCOVERY_URL` and, for Entra ID, `OIDC_TRUST_EMAILS=true`. Once you are in as an
admin, a provider saved on Admin → Sign-in (Google, or the same ID) replaces the one from
`.env`.

**OpenID Connect** (Microsoft Entra ID as the example):

1. Register an application in your identity provider, of type web, with the redirect URI
   `https://schedule.example.org/api/auth/callback/<ID>`, where `<ID>` is a short name you
   choose, such as `microsoft`. Create a client secret.
2. On Admin → Sign-in, add an OpenID Connect provider with that ID, the client ID and secret,
   and the provider's discovery URL (for Entra ID,
   `https://login.microsoftonline.com/<tenant>/v2.0/.well-known/openid-configuration`). The
   scopes must include `openid` and `email`.
3. Some providers, Entra ID among them, never say an address is verified. For those, tick
   "Trust this provider's email addresses"; the domain and roster checks still apply.
4. Use "Check the discovery URL" to see that the app can reach it.

For testing on a laptop, register a second client with the redirect URI
`http://localhost:3000/api/auth/callback/<ID>`.

## Admins

Admins run the app and may see and do everything: every page, everyone's reasons, notes and
emails, and every planner screen and action, as well as Admin's four screens. Any person can
be one alongside their other roles: a mentor who is also a planner, or a parent volunteer who
runs the server. Nobody can make themselves an admin.

- **Team:** number, name, brand color and logo (below).
- **Notifications:** the planners' Slack webhook (write-only, with a test message) and Slack
  reminders on or off.
- **Sign-in:** the sign-in providers and their buttons (above).
- **Admins:** who is an admin. Search by name to add someone; remove anyone but yourself.

On a new install, put your own team email in `ADMIN_EMAILS` and restart the app. People named
there are always admins and never wait for approval. After that, add admins in the app, or with the roster CSV's
optional `admin` column. If every admin account is lost, see [[Recovering admin access]].

## Team settings

Admin → Team holds the team number (optional), the team name and the brand color. The team
is named "Team 1619" where it has a number, otherwise by its name, in the top bar, the
sign-in page, page titles and calendar feeds. The brand color seeds
the whole Material 3 color scheme, light and dark (see [DESIGN.md](https://github.com/Team1619/otterschedule/blob/main/DESIGN.md)), so pick
the color your team already uses; the app keeps text readable whatever you choose.

### Logo and icon

Also on Admin → Team, up to three images, each PNG, WebP or SVG, 1 MB at most:

- **Logo:** on the sign-in page and beside the team name at the top of every page.
- **Dark-mode logo** (optional): shown instead in dark mode, such as a white version of the
  logo. Without it, the logo shows in both.
- **Icon** (optional): a square image for the browser tab and phone home screens.

The file's type is checked from its contents. An SVG must be a plain drawing: no scripts,
event handlers or links to other files. Images are stored in the database, so backups include
them, and they are public: the sign-in page shows them before anyone signs in. A logo with
small lettering reads better on the sign-in page than in the 40-pixel top bar; a simpler mark
or a wide version suits the top bar best.

Until an admin saves this page, the app uses `TEAM_NUMBER`, `TEAM_NAME` and `TEAM_COLOR`
from `.env`. With neither, the name is "Our team" and the color is Material 3's baseline
purple (`#6750A4`).

## Season config file

A JSON file describing one build season.
[`config/examples/team-1619/season.json`](https://github.com/Team1619/otterschedule/blob/main/config/examples/team-1619/season.json) is a
complete example. Copy it, change it for your team, then load it:

```bash
docker compose exec -T app npx tsx scripts/setup-season.ts - < season.json
```

In development, `npm run setup:season -- season.json` does the same.

The file is checked before anything is written, and problems are listed by field. Loading it
creates the season, its subteams, shift templates and special dates, and generates the
shifts. It creates no people. A file with a new `name` starts a new season, which becomes
the active one. Loading a file whose `name` already exists only adds subteams that are new;
other changes in it are ignored, so make them in the app.

After the first load, planners change the season in the app: Planner → Season settings,
Shift templates, Special dates, and Subteams (where they also add, rename and archive
subteams). Changes to templates and special dates wait on
Planner → Calendar changes until a planner applies them.

| Field | Meaning |
| --- | --- |
| `name` | Unique season name, e.g. `"2026–27 Build Season"` |
| `timeZone` | IANA time zone the team meets in, e.g. `"America/Denver"`. Every time in the file is in it |
| `kickoff`, `startDate`, `endDate` | Dates, `YYYY-MM-DD` |
| `signupOpens`, `signupDeadline` | The deadline is the end of its day. `signupOpens` is recorded and shown to planners; people can sign up as soon as the shifts exist |
| `rules` | Optional. A rule left out takes its default (below) |
| `subteams` | Each has a `name`, and optionally `assistantLeadRequired` (default `false`), `requiredSkills` (skills someone on each shift must hold) and `memberTargets` (`min`, `goal`, `optimal`, `cap` members per shift) |
| `templates` | Weekly shifts: `name`, `weekdays` (0 = Sunday … 6 = Saturday), `startTime` and `endTime` (`HH:MM`), `code` (`M`, `A` or `E` for morning, afternoon, evening), `meals` (`LUNCH`, `DINNER`) |
| `specialDates` | `type` (`NO_MEETING` or `FULL_DAY`), `from`, `to`, `label` (required for full days), `mealsServed` (full days only, default `true`). Full days run the Saturday shifts |

A minimal file:

```json
{
  "name": "2026–27 Build Season",
  "timeZone": "America/Chicago",
  "kickoff": "2027-01-09",
  "startDate": "2027-01-04",
  "endDate": "2027-04-30",
  "signupOpens": "2026-12-01",
  "signupDeadline": "2026-12-31",
  "subteams": [{ "name": "Mechanical" }, { "name": "Programming" }],
  "templates": [
    { "name": "Weekday evening", "weekdays": [1, 2, 4], "startTime": "18:00", "endTime": "21:00", "code": "E", "meals": [] },
    { "name": "Saturday", "weekdays": [6], "startTime": "09:00", "endTime": "15:00", "code": "M", "meals": ["LUNCH"] }
  ],
  "specialDates": [{ "type": "NO_MEETING", "from": "2027-03-04", "to": "2027-03-07", "label": "Regional" }]
}
```

### Rules and their defaults

| Rule | Default | Meaning |
| --- | --- | --- |
| `minMentorsPerShift` | 2 | Fewer mentors than this flags the shift and alerts planners |
| `minShiftsPerWeek` | 3 | Weekly minimum for members |
| `leadMinShiftsPerWeek` | 4 | Weekly minimum for member leads and assistant leads |
| `maxShiftsPerWeek` | 7 | Weekly maximum for members (a warning) |
| `requiredWeekdays` | `[2, 4]` | Members need a shift on one of these days each week (by default Tuesday or Thursday). `[]` turns the check off |
| `minCalendarShiftsForWeeklyCheck` | 5 | Weeks with fewer shifts than this on the calendar skip the weekly checks |
| `lateDropWindowHours` | 24 | Drops this close to the start are marked late |
| `reminderTime` | `"18:00"` | When the Slack reminders go out, in team time |
| `deadlineReminderDays` | 3 | How many days before the signup deadline the signup reminder goes out |

What each rule does is in [Business rules](https://github.com/Team1619/otterschedule/blob/main/docs/business-rules.md).

## Roster CSV

A header row, then one row per person:

```
name,email,kind,primary_subteam,secondary_subteams,lead_role,planner,meal_coordinator
Avery Example,avery.example@example.org,member,Fabrication,Drive Team,lead,,
Pat Mentor,pat.mentor@example.org,mentor,Robot Software,,lead mentor,yes,
Jo Parent,jo.parent@example.org,volunteer,,,,,yes
```

- `kind`: `member`, `mentor` or `volunteer`. `student` is also accepted and means member.
  Volunteers have no subteam and never sign up.
- `secondary_subteams`: separated by `;`.
- `lead_role`, on the primary subteam: `lead`, `assistant lead`, `lead mentor`, or blank.
- `planner`, `meal_coordinator`: `yes` (or `y`, `true`, `1`, `x`) or blank. Only mentors can
  be planners.
- `admin` (optional): `yes` or blank, for anyone. Without the column, an import leaves admin
  rights as they are.
- Columns can come in any order; header names are not case-sensitive.
- Subteam names must match the app's (Planner → Subteams).

The first import runs on the command line, because nobody can sign in until the roster
exists; mark at least one mentor as a planner. It previews by default:

```bash
docker compose exec -T app npx tsx scripts/import-roster.ts - < roster.csv          # preview
docker compose exec -T app npx tsx scripts/import-roster.ts - --apply < roster.csv  # apply
```

Later imports happen in the app (Planner → Roster import), which lists every bad line and
shows the changes before saving. Either way:

- People are matched by email. A changed address is a new person: the old entry is
  deactivated.
- People missing from a new file are deactivated, never deleted. They can no longer sign in
  and their upcoming signups are dropped. Re-adding them reactivates them, but does not bring
  their dropped signups back.
- The import refuses a file with no planners, or one that removes the planner running it.
- A file that would deactivate a large part of the roster (more than 5 people and more than
  20%) needs confirming: a tick box in the app, `--allow-large` on the command line.
- Someone who becomes a volunteer loses their upcoming signups. Someone moved to another
  subteam keeps theirs, under the new subteam.
- The `name` column is the roster name. Someone who set a preferred name in Settings keeps
  it; the roster name still updates.
- Someone who set their own subteams in Settings keeps them, and the import leaves their
  subteams and lead role alone, until a planner clicks "Use the roster's subteams" on their
  page (or they become a volunteer).

The CSV is real member data. Delete it from the server after importing.

## Slack

OtterSchedule posts to Slack through **incoming webhooks**: a private link per channel that
lets the app post a message there. It needs no bot token, no scopes and no Slack admin
settings beyond installing one app. Slack is optional; without it, the same events can still
come as push notifications.

### What goes where

| Channel | Set on | Gets |
| --- | --- | --- |
| The planners' channel (one) | Admin → Notifications (until then, `SLACK_WEBHOOK_PLANNERS` in `.env`) | After the signup deadline, a mentor's drop that leaves a shift below the mentor minimum; an in-app roster import that leaves upcoming shifts short of mentors |
| Each subteam's channel (optional, one each) | Planner → Subteams | Drops after the deadline; the signup reminder a few days before the deadline; the evening-before headcounts for each meeting day |

A subteam without a webhook gets no reminders, and its drop messages go to the planners'
channel instead. Two subteams can share a channel: give both the same link.

Slack channels include members, so messages name who dropped and which shift, never a reason,
a note or an email.

### 1. Make the channels

In Slack, make the channels first, for example `#planners` (private is fine) and
`#fab-shifts`, `#cad-shifts` for subteams. For a **private** channel, the person doing the
setup must be in it, or Slack won't offer it in step 3.

### 2. Create one Slack app for the team

You need this once per Slack workspace; every channel's link comes from the same app.

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and sign in to your team's
   workspace.
2. **Create New App** → **From scratch**. Name it `OtterSchedule` (this is the name messages
   are posted under) and pick your team's workspace. **Create App**.
3. Optional, so messages look like they come from the team: **Basic Information** →
   **Display Information**: add the team logo as the app icon and a short description, then
   **Save Changes**.
4. In the sidebar, **Incoming Webhooks** → turn **Activate Incoming Webhooks** on.

If your workspace requires admin approval for apps, Slack asks you to request the install
instead; a workspace admin approves it, then carry on with step 3.

### 3. Add a webhook for each channel

Still on **Incoming Webhooks**:

1. **Add New Webhook to Workspace** (Slack may label it **Add New Webhook**).
2. Pick the channel, then **Allow** (or **Authorize**).
3. Back on the page, under **Webhook URLs for Your Workspace**, copy the new link. It looks like
   `https://hooks.slack.com/services/T…/B…/…`.

Repeat for each channel. Each link posts to one channel only.

**Treat each link like a password.** Anyone with it can post to that channel. Don't paste it
in chat, an issue or a commit; Slack revokes links it finds in public places. OtterSchedule
never shows a saved link again and never logs it.

### 4. Paste the links into OtterSchedule

- **Planners' channel:** Admin → Notifications → paste the link into **Planners' Slack
  webhook** → **Save** → **Send a test message**.
- **Each subteam:** Planner → Subteams → open the subteam → **Slack channel** (its name
  without the #, e.g. `fab`, shown in the app) and **Slack incoming webhook URL** → **Save** →
  **Send a test message**.

**Send a test message** appears once a webhook is saved. A saved link shows as "A webhook is
set. Leave blank to keep it."; paste a new one to replace it, or tick **Remove the webhook**.

The test says "Test message sent." when Slack took it. "Slack did not accept the message.
Check the webhook." means the link was wrong or has stopped working (see below). Only
`https://hooks.slack.com/services/…` links are accepted.

### 5. Turn on the reminders

Reminders go to subteam channels only:

- Admin → Notifications: Slack reminders on (`REMINDERS=off` in `.env` stops them whatever
  this says).
- Planner → Season settings: **Send at** (default 6 pm, team time) and **Signup reminder,
  days before the deadline** (default three).

The app checks every 10 minutes and records each reminder it sends, so a restart never
repeats one. See [[Deployment#slack-reminders]].

### When messages stop

A failed post never blocks or undoes anything in the app; it is only logged:

```bash
docker compose logs app | grep "Slack:"
```

| Log line | Meaning | Fix |
| --- | --- | --- |
| `Slack: post failed: Slack responded 404` or `403` | The channel was deleted or made off-limits, or the webhook or app was removed | Make a new webhook (step 3) and paste it in again |
| `Slack: post failed: Slack responded 410` | The channel was archived | Unarchive it, or make a webhook for another channel |
| `Slack: post failed: The operation was aborted due to timeout` | Slack didn't answer within 5 seconds | Usually passes; check the server can reach `hooks.slack.com` if it keeps happening |
| `Slack: webhook URL is not a Slack incoming webhook; not sent.` | A link that isn't `https://hooks.slack.com/services/…` | Paste the link from step 3 |

To move a subteam to another channel, add a webhook for the new channel and paste it over the
old one. Removing the app from the workspace turns off every link at once.

The subteam webhooks are stored in the database, so treat backups as sensitive.
