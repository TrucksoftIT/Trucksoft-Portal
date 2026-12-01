# TruckSoft Apps directory

A single static page that lists TruckSoft's apps, with a link to each one.
It replaces the old Staff Portal (the Next.js app in `web/`), which had
logins, a database, a "vault" and Zoho sign-in. This page has none of that:
no server-side code, no database, no logins, no forms. Each app keeps its own
sign-in, and the page tells staff which one to use.

```
directory/
  site/index.html   the page (all the app cards live here)
  site/logos/       logos used on the page
  Caddyfile         serves site/ as plain files, with safety headers
  Dockerfile        Caddy 2.11.9, runs as a non-root user
  compose.yml       one container on 127.0.0.1:8040, read-only, no capabilities
```

## Editing the app list

Open `site/index.html`. Each app is one `<li>` block inside a section
(Operations, Maintenance, Finance, Human resources, Help and ideas, Other tools).

Add an app by copying a block and changing the link, logo, name, description
and sign-in line:

```html
<li>
  <a class="tile" href="https://example.trucksoft.com.ng/" rel="noopener">
    <span class="chip"><img src="logos/chariot-blue.png" alt="" width="34" height="34"></span>
    <span class="info">
      <span class="name">App name</span>
      <span class="desc">One line on what it is for</span>
      <span class="signin">Sign in with your ERP account</span>
    </span>
  </a>
</li>
```

- Sign-in lines in use: "Sign in with your ERP account", "Has its own sign-in",
  "Sign in with your company Zoho account". Leave the line out if the app has no sign-in.
- Logos: TruckSoft apps use a coloured mark from `site/logos/`. Vendor systems on
  TruckSoft web addresses use `chariot-white.png` on a dark chip
  (`<span class="chip ink">`). Other companies' tools get two letters instead of a
  logo (`<span class="chip mono" aria-hidden="true">ZB</span>`).
- "Coming soon": use `<div class="tile soon">` instead of `<a ...>`, drop the
  sign-in line and add `<span class="badge">Coming soon</span>`. It has no link.
- Leave out admin-only and IT-only tools. This page is public.

Then rebuild and restart the container (below).

Where the list came from: `web/src/lib/catalog-seed.ts`. Left out on purpose:
"API Health" (IT-only) and "Portal Admin" (the old Portal's own admin screen,
which goes away with it).

## Run it on your own computer

Quick look, no tools needed: open `site/index.html` in a browser.

With Docker (from this `directory/` folder):

```sh
docker compose up -d --build
curl -I http://127.0.0.1:8040/
docker compose down
```

## Proposal: swap the old Portal for this page on the server

For the owner to approve before anyone runs it. Same web address
(portals.trucksoft.com.ng), same local port (127.0.0.1:8040), so the Windows Caddy
needs no change.

Steps, inside the server's Ubuntu (WSL) shell:

1. Copy this `directory/` folder to the server, for example to `/srv/directory`.
2. Build the new image while the old Portal is still running (no downtime yet):
   ```sh
   cd /srv/directory && docker compose build
   ```
3. Stop the old Portal. Stop only; do not delete. The old web container was broken
   into, so keep it stopped and untouched in case it needs to be examined, and keep
   its database volume.
   ```sh
   docker stop trucksoft-portal-web-1 trucksoft-portal-db-1
   docker update --restart=no trucksoft-portal-web-1 trucksoft-portal-db-1
   ```
4. Start the directory on the same port:
   ```sh
   cd /srv/directory && docker compose up -d
   docker compose ps          # should say "healthy" within a minute
   curl -I http://127.0.0.1:8040/
   ```
5. Open https://portals.trucksoft.com.ng on a phone and click a few cards.

What this does not cover: stopping the container ends the hidden program inside
it, but the server itself should still be checked for anything the break-in left
behind. That is a separate task.

### Undo

```sh
cd /srv/directory && docker compose down
```

This frees port 8040. Do not restart the old Portal web container: it is the one
that was broken into. If the old Portal is truly needed again, rebuild it from a
patched version first.

## Safety settings, in short

- The page has no scripts and no forms. The browser is told to load nothing from
  other sites and to refuse being shown inside another site's frame.
- The container's files are read-only, it runs as a normal (non-admin) user, has
  every special permission removed, and is capped at 64 MB of memory.
- It only listens on the server itself (127.0.0.1). The Windows Caddy in front
  handles the secure connection.
