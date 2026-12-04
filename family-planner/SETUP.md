# Family Planner: setup checklist

Things only Reash can do (they need your logins, card or email). Do them in
this order; each takes 5 to 15 minutes. When you're back, tell Claude which
steps are done and it picks up from there.

**Never paste passwords, tokens or keys into the chat.** Save them in your
password manager. Claude will show you a secure form when it needs one.

---

**Progress (4 Dec 2026):** steps 1 to 4 done. The database is live in London
with your data loaded, and Reash is on the list as a parent. The Claude key is saved
in the project's server secrets. Left: 5 (Google sign-in), 6 (addresses) and 7 (web host).

## 1. GitHub repository (2 minutes) ✅ done

1. Go to **github.com/new** (signed in as `reashninja-sys`).
2. Repository name: `family-planner`.
3. Choose **Private**.
4. Tick **Add a README file** (so the repository isn't empty).
5. Click **Create repository**.

Tell Claude: "the family-planner repo is ready". It will connect it to the
session and push the first code.

## 2. App name ✅ done: "Our Week"

Pick the name that will show under the icon on your home screens (and that
you'd say out loud if we ever add Alexa). Ideas: **Our Week**, **Home Base**,
**The Fridge**, **Kitchen Table**, **Who's Home**. Short and easy to say is
best.

## 3. Supabase account and access token (5 minutes) ✅ done

Supabase holds the app's data, your logins and the scheduled jobs. Free tier.

1. Go to **supabase.com** and click **Start your project**.
2. Sign up with **Continue with GitHub** (easiest) or your email.
3. If asked to create an organisation, name it e.g. "Family", plan **Free**.
4. **Don't create a project yourself**; Claude will create it in the London
   region with the right settings.
5. Open your **account settings** (your avatar, top right) and go to
   **Access Tokens**.
6. Click **Generate new token**, name it `claude-family-planner`, and copy it
   into your password manager. It's only shown once.

Tell Claude: "Supabase token ready". It will send a secure form for the token,
then create the project and database.

## 4. Anthropic Console (Claude API) account (10 minutes) ✅ done

This powers the typing, mic and email features. Separate from your Claude Pro
subscription.

1. Go to **console.anthropic.com** and sign up (any email).
2. Go to **Billing** and add your card.
3. Buy prepaid credits: **$5 to $10** is plenty to start (roughly 3 to 6
   months of normal use).
4. **Leave auto-reload switched off.** With prepaid credits and no
   auto-reload, the app simply stops using Claude when credits run out, so it
   can never overspend. This is the £5 cap in practice.
5. If you see a **Limits** or **spend limit** setting, set the monthly limit
   to about **$6** as a second safety net.
6. Go to **API Keys**, click **Create Key**, name it `family-planner`, and
   copy it into your password manager. It's only shown once.

Then in Supabase: open the **our-week** project, **Edge Functions**, **Secrets**,
and add `ANTHROPIC_API_KEY` with the key as its value. To renew a key: create a
new one, paste it over the old value there, then delete the old key in the Console.

## 5. Google sign-in (10 minutes, do after step 3)

This lets everyone sign in with their Google account. Claude needs the
Supabase project to exist first, because Google asks for a web address that
includes the project's ID. Claude will give you that exact address.

1. Go to **console.cloud.google.com**, signed in as yourself.
2. At the top, open the project picker and click **New project**. Name it
   `family-planner` and create it.
3. In the menu, go to **APIs & Services** then **OAuth consent screen** (it
   may be called **Google Auth Platform**).
4. Fill in: app name (from step 2), your email as support email, audience
   **External**.
5. Leave it in **Testing** mode and add each person who'll sign in under
   **Test users**: your Google address, Kathy's, and any teenager who wants
   access. (Up to 100 people; this also acts as a second guest list.)
6. Go to **Credentials**, click **Create credentials** then **OAuth client ID**.
7. Application type: **Web application**. Name: `family-planner`.
8. Under **Authorised redirect URIs**, paste exactly:
   `https://irqiszkkvmicoyefscyg.supabase.co/auth/v1/callback`
9. Click **Create**. Copy the **Client ID** and **Client secret** into your
   password manager.

Tell Claude: "Google sign-in ready". It will send a secure form for the two
values, or tell you exactly where to paste them in Supabase.

## 6. Who can sign in (whenever)

Write down the Google addresses for:

- Reash: you
- Kathy
- Any of Poppy, Leo and Eric who want access now (Cora and Oli later)

Tell Claude the addresses when you're ready; they go on the app's guest list
as parent or child accounts. (Email addresses are fine to share in the chat;
just not passwords or keys.)

## 7. Free web host: Cloudflare Pages (5 minutes, do after step 3)

This puts the app on a web address you open on your phones. Free, no card.

1. Go to **dash.cloudflare.com/sign-up** and create an account.
2. In the menu, go to **Workers & Pages**, click **Create**, then the **Pages**
   tab, then **Connect to Git**.
3. Connect your GitHub account and give it access to **only** the
   `family-planner` repository.
4. Pick `family-planner`. Set:
   - Project name: `our-week` (this becomes the address, e.g. `our-week.pages.dev`)
   - Framework preset: **None**
   - Build command: `npm run build`
   - Build output directory: `dist`
5. No environment variables are needed (the database address is already in
   the code).
6. Click **Save and Deploy**. Tell Claude the address it gives you.

From then on, every change Claude pushes goes live on its own within a minute
or two.

---

## What Claude does once these are done

- Connects the repository and builds the basics: who's home (custody,
  holidays, handovers), calendar, shopping lists, dishwasher rota, parent and
  child accounts.
- Creates the Supabase project and database, and imports the prototype's
  holidays and changes.
- Puts the web app on a free host and gives you the link to install on both
  phones.
