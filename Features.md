OtterSchedule replaces the build-season signup spreadsheet. Members and mentors sign up for
the shifts they will come to, leads see who is coming and who is missing, planners run the
season, and everyone with a lead role sees at once when a shift has too few mentors.

Who can open what is in [Business rules](https://github.com/Team1619/otterschedule/blob/main/docs/business-rules.md#roles-and-permissions).

## People and roles

Everyone on the roster is a **member**, a **mentor** or a **volunteer**. Members and mentors
sign up for shifts. Volunteers, such as a parent who coordinates meals, never do and never
count as mentors. On top of that, a person can be:

- on one primary subteam and any number of secondary ones;
- a subteam's **lead** or **assistant lead** (members) or **lead mentor** (mentors);
- a **planner** (mentors only), who runs the season and can edit anyone's signups;
- a **meal coordinator**, who sees meal headcounts;
- an **admin** (anyone), who sees and does everything: every page and all data, every
  planner screen, and the Admin screens.

A person holds several of these at once, and any of them can also be an **admin**.

There are no passwords: people sign in with their team account through Google or any
OpenID Connect provider an admin has set up. People come onto the team two ways:

- **The roster CSV**, which planners import: everyone in it is in.
- **Signing in with a team email.** Someone not on the roster joins waiting for approval,
  unless an admin has turned on open joining (Admin → Sign-in): then they get straight in as
  a member. People in `ADMIN_EMAILS` never wait.

## Onboarding and requests

On first sign-in everyone sets themselves up: name, pronouns, picture, whether they are a
member, mentor or volunteer, their subteams, and any lead role they hold. The kind and lead
role are requests: a planner or admin approves them on **Planner → Requests**. Someone new
waits on a "thanks, a planner will let you in" screen until then, and planners get a Slack
note. With open joining on, a new person gets in as a member right after onboarding; asking
to be a mentor or a lead still waits for a planner. Nobody can pick planner, meal coordinator
or admin.

Later, people ask for another kind or lead role from Settings. On Requests, planners let new
people in (choosing their kind, with or without the lead role they asked for), turn them
away, or approve or decline each change. Approve a mentor only after FIRST screening.

## Season calendar

A season has a start, an end, a kickoff, a signup deadline, a time zone and a set of rules.
Its shifts come from **shift templates** (for example "Weekday evening, Mon Tue Thu Fri,
6–9 pm") and **special dates**:

- **No meeting:** no shifts on those days (competitions, travel, holidays).
- **Full day:** the Saturday shifts instead of that day's own (school holidays, spring
  break), with a switch for whether meals are served.
- **Exception:** a one-off shift, such as a small group meeting during a competition week.

Changing templates or special dates does nothing to the calendar until a planner opens
Calendar changes, reviews what would change (including every shift people have signed up
for), and applies it. Shifts that have started never change. A planner can also edit,
cancel, reopen or reset one shift on its own.

## Sign up

One week at a time, on a phone or a laptop. The arrows step a week; tapping the week's
dates opens a picker to jump to any week of the season, with the days you are signed up for
marked.

- Each day lists its shifts with times and meals. Days with no shifts because of a
  competition say so by name.
- **Sign up** takes one tap. Someone on two or more subteams picks which one the signup is
  under; one signup per shift. The picker starts on the subteam they already use for that
  weekly shift in other weeks (Tuesday evenings with Drive Team, say), else their primary
  one. **Change subteam**, under More, moves a signup later.
- Each shift shows a plain count: members see how many from their subteam are signed up,
  mentors see their subteam's mentors and the team's. Someone on several subteams sees the
  count for each of them, so they can pick where they are needed.
- **At cap:** when a subteam already has its maximum of members on a shift, its members see
  "At cap" and are asked to confirm before signing up anyway.
- **Drop** a shift. Through the signup deadline it is a draft: no reason, nobody notified.
  After the deadline a reason is required (sick or conflict, with an optional note) and the
  subteam's leads hear about it in Slack.
- **Running late** keeps the shift and adds an optional note. **Change subteam** moves a
  signup to another of the person's subteams and never needs a reason.
- A mentor whose drop would leave a shift short of mentors is warned before confirming.
- The week summary warns members who are under the weekly minimum, over the maximum, or have
  no shift on a required weekday (Tuesday or Thursday by default).

**Repeat weekly** fills the whole season in one go, until the signup deadline: tick the
shifts you come to every week, pick a subteam for each, preview, then add. The preview lists
the dates it skips (full days, which you add by hand) and the weeks that will still break a
weekly rule. It only adds, never drops, and running it twice adds nothing new.

- **Undo:** right after adding, "Added N shifts" has an Undo button, and Repeat weekly shows
  your last run while it can still be undone. Undo removes the shifts that run added as if
  you had never signed up: no drop is recorded and nobody is notified. Shifts you have
  dropped or signed up for again since stay as they are. Open until the signup deadline.
- **Stop repeating** (the second tab on Repeat weekly) drops a weekly shift for the rest of
  the season: tick the shifts you no longer come to, see how many are coming up, preview,
  then drop them all. It stays open after the deadline (Sign up shows a Stop repeating
  button then). After the deadline one reason covers all of them, and each subteam's leads
  get one message listing the dates. The preview warns about shifts it would leave short of
  mentors.

## Settings

From the account menu, at the top right of every page, along with the theme and Sign out:

- **Profile:** a preferred name (blank uses the roster's), pronouns, and a picture. The
  picture comes from the sign-in provider (Google) when there is one, and can be replaced or
  removed; a removed picture is not brought back. Pictures and pronouns show next to names in
  the app, only to people signed in.
- **Crop and straighten:** choosing a picture (here, during onboarding, or in Admin → People)
  opens an editor first, full screen on phones: drag, pinch, scroll or use the arrow keys to
  move and zoom, a slider straightens by up to 45° either way, and buttons turn by 90°. The
  round preview shows the avatar as it will look. **Use this picture** uploads a 512 px
  square; **Cancel** keeps the current picture. Phone photos come in the right way up.
  Without JavaScript the plain upload still works.
- **Subteams:** members and mentors pick their primary subteam and any others they are on.
  Upcoming signups under a subteam they leave move to their primary one. Someone who leads a
  subteam stays on it.
- **Notifications** (planners, admins and leads): push notifications on this phone or
  computer, even with the app closed. Turn them on on each device; choose what to hear about:
  people waiting to join, role requests and shifts short of mentors (planners and admins), or
  drops on subteams you lead (leads). A test button checks it works. On iPhone and iPad, add
  OtterSchedule to the Home Screen first (Share → Add to Home Screen) and turn them on there.
- **Appearance:** light, dark or the device's setting.
- **On the roster:** the official name, email and roles, to check; a planner fixes mistakes.

## Home

What is next for you, and what needs you. Under the greeting: today's date and where the
season stands (how long until signups close, week n of the season, or that it is over).

- **Up next** (members and mentors): your next shift: day, time, subteam, meals, how many
  from your subteam are coming and, for mentors and leads, its mentor seats. On the day,
  "I'm running late" is one tap; "Change or drop" opens that week in Sign up. With no
  signups yet: the deadline, Sign up and Repeat weekly.
- **This week:** Monday to Sunday, the days you come in, and whether the week meets your
  weekly minimum. Before the season, how many shifts you have and which weeks fall short.
- **Needs attention**, from what each role already sees elsewhere: shifts short of mentors
  (mentors, leads, planners, admins; a mentor can sign up for one right there), members of your subteam who have not signed up
  (leads and the subteam's mentors), requests waiting and calendar changes not applied
  (planners, admins), and your own role request.
- **Next meals** (meal coordinators): the next meals' headcounts and who is providing them.
- **My calendar** (members and mentors): your shifts in your own calendar app.

## Calendar

- **Season map:** the whole season on one phone-width grid, a row per week, showing only
  your own shifts. Full days, no-meeting days and competitions stand out, and kickoff and the
  last meeting are labeled. Tapping a week opens it below.
- **Week and month views** of the team calendar: every shift with its time, cancelled shifts
  marked, special dates labeled. Planners get a link from each shift to its edit page.

The calendar never shows coverage; that lives on Coverage.

## Coverage

One week at a time, with a subteam filter and a **Needs mentors** filter that shows only
the shifts short of mentors.

- Each shift shows its mentors, members and total. The **mentor seats** show how many of the
  required mentor places are filled, and a shift below the minimum is flagged.
- Each subteam's member count is colored against its targets: below the minimum, at the
  goal, at optimal.
- **Mentor gaps:** every upcoming shift short of mentors.
- **Member gaps:** upcoming shifts where a subteam is below its member minimum.
- **Days without the lead:** meeting days where neither a subteam's lead nor its assistant
  lead is signed up, for the subteams you can open on My subteam.
- The three gap lists are grouped by week, each week with its count and a link that opens
  Coverage at that week. The next four weeks show; **Show all** opens the rest. Member gaps
  and Days without the lead follow the subteam filter; Mentor gaps always cover every shift,
  as the mentor minimum is per shift.
- A shift's **roster**: names by subteam, each marked member or mentor, plus running late,
  who dropped and why, according to the viewer's role.
- **Sign up where you find a shift:** a shift's page has **Sign up for this shift** (or
  **Change or drop** when you are on it, which opens Sign up at that shift), and mentors get a
  one-tap **Sign up** on each shift short of mentors in the week. It follows the same rules
  as Sign up. A snackbar then offers **Undo** for 10 minutes, which takes the signup back
  with no drop recorded.

## My subteam

For a subteam's leads, its mentors and planners:

- **Not signed up yet:** members of the subteam with no signups this season, to chase before
  the deadline.
- **Below the weekly minimum:** members whose primary subteam it is, with upcoming weeks that
  break a weekly rule, and how many.
- **Subteam calendar link:** a feed of who from the subteam is signed up for each shift,
  with the same add buttons as My calendar.
- **CSV export** of the subteam's signups.
- **Skills** (subteams with required skills): upcoming shifts where nobody signed up holds a
  required skill, and an import for the sign-off chart (a CSV with one column per skill).

## Meals

For meal coordinators and planners, four weeks at a time: a card per day with each meal's
headcount and the split of members and mentors. Each person counts once per meal; the page
never loads the names of people signed up.

Each meal has a **Provided by** field for who is bringing it, such as a family or a
restaurant. It is free text, never linked to anyone on the roster, and only shows on this
page. Leave it blank for "nobody yet".

## Calendar feeds

- **My calendar:** every member and mentor can make a private iCal link to their own shifts
  (from Home or Settings). **Add to Google Calendar** opens Google Calendar's "Add this
  calendar?" prompt; **Apple Calendar, Outlook or other app** opens the device's calendar
  app; the link can also be copied and added by hand. Add it to Google Calendar on a
  computer: Google's phone app shows the prompt but doesn't add the calendar. To see it on a
  phone, open the Google Calendar app → Settings → the calendar's name → turn on **Sync**.
  Google names the calendar after its link; to give it a better name, open its settings in
  Google Calendar and rename it. Members can share their link with their parents. Drops and
  cancellations update it,
  though Google can take up to a day to catch up. Resetting it makes a new link and the old
  one stops working. A planner can turn it off.
- **Subteam feed:** per subteam, made or reset by its leads, its mentors or planners, listing
  who from the subteam is signed up for each shift.

Feeds are long random URLs. A personal feed carries shift times and the subteam, never names
of other people or reasons.

## Planner

- **People and signups:** find anyone by name or subteam and edit their week exactly as they
  would, including Repeat weekly, its Undo (at any time) and Stop repeating. An edit that
  breaks a rule shows a warning naming the rule; saving anyway is recorded with the
  planner's name.
- **Roster import:** upload or paste the CSV, see every bad line and a preview of the
  changes, then apply. People left out are deactivated, never deleted.
- **Season settings:** name, dates, signup deadline, rule thresholds and reminder times.
- **Shift templates, Special dates, Calendar changes** and single-shift editing, as above.
- **Subteams:** add, rename and remove subteams; each one's Slack webhook (with a test
  message) and member targets per shift (minimum, goal, optimal and cap). A subteam nobody
  used is deleted; one with history is archived: its people leave it, upcoming signups move
  to their primary subteam, and it can be restored later.

## Admin

- **People:** everyone in the app, including volunteers, people waiting and people
  deactivated. Open someone to change anything: names, pronouns, email, picture, member,
  mentor or volunteer, the planner, meal coordinator and admin roles, subteams and lead
  roles; deactivate or reactivate them, sign them out everywhere, or turn off their calendar
  link. **Delete for good** removes someone who should never have been there (a service
  account that signed in by mistake, a duplicate). It works only for someone with no
  signups and who never signed anyone else up, who isn't you and isn't in `ADMIN_EMAILS`;
  anyone else is deactivated instead, which keeps their history.
- **Team:** number, name, brand color and logo. The color generates the app's whole color
  scheme; the logo (with an optional dark-mode version and a square icon) shows on the sign-in
  page, at the top of every page and in the browser tab.
- **Notifications:** the planners' Slack webhook, with a test message, and Slack reminders on
  or off.
- **Sign-in:** the providers on the sign-in page (Google, or any OpenID Connect provider such
  as Microsoft Entra ID), with each button's label, icon, style and order.
  Also **open joining**: whether new people with a team email get straight in, or wait for a
  planner.
- **Admins:** add someone by name, or remove an admin. Nobody removes themselves.

## Slack

- The planners' channel hears when, after the deadline, a mentor's drop leaves a shift short
  of mentors, and when an in-app roster import leaves upcoming shifts short.
- A subteam's channel hears about drops after the deadline (marked late within 24 hours of
  the shift; Stop repeating sends one message for the whole batch), gets a reminder a few
  days before the signup deadline with how many people whose primary subteam it is have not signed up, and the evening before each meeting day gets that day's headcounts.

Messages never carry reasons, notes or emails. The same events can also come as push
notifications, which each person turns on in Settings.

## Accessibility and devices

The interface follows Material 3 and targets WCAG 2.2 AA in light and dark, checked with axe
on every screen. The full signup and drop flow works on a 390 px phone. Light, dark or the
device's setting is a choice in the top bar, and a higher-contrast scheme follows the
system's "increase contrast" setting.
