# Admin subdomain setup

The admin subdomain is served through a Cloudflare Worker that fetches the
existing GitHub Pages site. Keep the repository's `CNAME` set to
`dojiyestore.com`.

## 1. Add the Cloudflare DNS record

In the `dojiyestore.com` Cloudflare zone, add:

- Type: `CNAME`
- Name: `dhabar`
- Target: `dojiyestore.com`
- Proxy status: Proxied (orange cloud)

## 2. Require Cloudflare Access with an email PIN

In Cloudflare Zero Trust, go to **Integrations → Identity providers → Add new
identity provider → One-time PIN**. This sends a short-lived code to an
approved email address and avoids the Google account chooser.

In Cloudflare Zero Trust, go to **Access controls → Applications** and edit
the existing application for `dhabar.dojiyestore.com` (or create a
**Self-hosted** application for that hostname if it does not exist). Protect
the whole hostname and leave the path empty. In its **Allow** policy, keep the
allowed email `khadarqadafi@gmail.com` and add **One-time PIN** as a required
login method. Do not add a public/bypass policy. If Google login is enabled
for other Access applications, leave it enabled globally but do not allow it
for this admin application.

### Require a fresh PIN regularly

Cloudflare Access keeps a session after a successful PIN sign-in. To use the
shortest global session, go to **Access controls → Access settings → Set your
global session duration** and choose **15 minutes**. Also set the admin
application and its Allow policy session durations to **15 minutes**.

Cloudflare's minimum global session is 15 minutes, so it cannot guarantee a
new PIN on every page visit within that window. To force a fresh sign-in
immediately, use a new Incognito window and close all Incognito windows after
each use.

## 3. Deploy the admin proxy Worker

Create a Cloudflare Worker, paste the contents of
[`cloudflare-admin-proxy.mjs`](./cloudflare-admin-proxy.mjs), and deploy it.
Then add a Worker route for `dhabar.dojiyestore.com/*` in the
`dojiyestore.com` zone and select that Worker.

The Worker serves the existing site through the subdomain. The site detects
admin mode from the `dhabar.dojiyestore.com` hostname, so it does not add or
expose an `?admin=1` parameter. It does not change the public store at
`https://dojiyestore.com`.

The public domain must not use `?admin=1`. Admin mode is selected only by the
`dhabar.dojiyestore.com` hostname. If bookmarks or browser history contain
`dojiyestore.com/?admin=1`, remove the old bookmark/history entry; that URL is
no longer an admin route.

## 4. Block the public admin parameter in Cloudflare

In **Rules → Redirect Rules** for the `dojiyestore.com` zone, create an
edge redirect for:

- If: `http.host eq "dojiyestore.com" and http.request.uri.query contains "admin"`
- Then: redirect to `https://dojiyestore.com/`
- Status: `302`

This is the strongest protection for the public hostname. The store code also
redirects this parameter away as a fallback if Cloudflare has not propagated
the rule yet.

## 5. Verify

Open `https://dhabar.dojiyestore.com` in a private/incognito window:

- Cloudflare Access should require sign-in before the admin page loads.
- Access should request the allowed email and send it a one-time PIN.
- After Access verifies the PIN, the existing Supabase admin sign-in should
  still require the admin email and password.
- The public store should remain available at `https://dojiyestore.com`.

If Access or the Worker route is not configured, the admin subdomain is not
ready for use. The Worker code being present in GitHub does not configure
Cloudflare DNS, Access, or deployment by itself.

For current Cloudflare instructions, see [One-time PIN login](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)
and [Access session management](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/).
