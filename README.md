# Authentik behind Caddy, with Microsoft Entra ID sign-in

This is a home lab write-up. I run Authentik in Docker on my Windows PC, put Caddy in front of it so it works over HTTPS, and then connect it to Microsoft Entra ID so users can log in with their Microsoft work accounts. I wrote down everything in the order I did it, including the things that broke, because most of the time I lost was on the small stuff.

![Architecture](docs/architecture.png)

The browser talks to Caddy on `auth.lab.local`, Caddy forwards to the Authentik server, and the server keeps its data in PostgreSQL. When someone clicks the Microsoft button, the browser is sent to Entra, comes back with a code, and Authentik exchanges that code for the user's profile behind the scenes.

## What I used

- Windows 11 with Docker Desktop (WSL 2 backend)
- Authentik 2026.11.1, from the official docker-compose file
- Caddy 2 as the reverse proxy
- A Microsoft Entra tenant (the default directory) with two test users, Paul and Olga
- Windows PowerShell 5.1

## Part 1: Authentik with HTTPS

### Folder and compose file

```powershell
mkdir C:\authentik; cd C:\authentik
Invoke-WebRequest https://goauthentik.io/docker-compose.yml -OutFile docker-compose.yml
```

I skipped this download the first time, and `docker compose pull` just said `no configuration file provided: not found`. The override file on its own is not enough, the main compose file has to be in the same folder.

### Secrets

My first attempt used `RandomNumberGenerator::Fill`, which only exists in PowerShell 7. On 5.1 it fails and still writes broken lines into `.env`, so I deleted the file and used this instead:

```powershell
function New-Secret($n){
  $b = New-Object byte[] $n
  $rng = [Security.Cryptography.RandomNumberGenerator]::Create()
  $rng.GetBytes($b); $rng.Dispose()
  [Convert]::ToBase64String($b)
}
"PG_PASS=$(New-Secret 36)"              | Add-Content .env -Encoding ascii
"AUTHENTIK_SECRET_KEY=$(New-Secret 60)" | Add-Content .env -Encoding ascii
"COMPOSE_PORT_HTTP=127.0.0.1:9000"      | Add-Content .env -Encoding ascii
"COMPOSE_PORT_HTTPS=127.0.0.1:9443"     | Add-Content .env -Encoding ascii
```

The last two lines keep Authentik's own ports on localhost, so the only way in from outside is through Caddy.

### Caddy

`Caddyfile` (in this repo):

```
auth.lab.local {
    tls internal
    reverse_proxy server:9000
}
```

and `docker-compose.override.yml` (also in this repo) adds the Caddy container next to Authentik. Compose picks up the override file by itself, so I never edited the downloaded file.

Small warning: if you create the Caddyfile in Notepad, make sure "Save as type" is set to All files. Mine ended up as `Caddyfile.txt` once, and a stray file called `auth.lab.local {.txt` showed up in the folder too. Writing the files from PowerShell avoided all of that.

### Start it

```powershell
docker compose pull
docker compose up -d
docker compose ps
```

PowerShell shows the Docker progress output in red as if it were an error. It isn't. I just waited until the server container said `healthy`.

### Hostname and certificate

`tls internal` makes Caddy sign its own certificate, so the browser has to trust Caddy's root CA. In an admin PowerShell:

```powershell
Add-Content C:\Windows\System32\drivers\etc\hosts "127.0.0.1  auth.lab.local"
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt .\root.crt
certutil -addstore -f "ROOT" .\root.crt
```

Then I restarted the browser and opened `https://auth.lab.local/if/flow/initial-setup/` to set the `akadmin` password. The email asked on that page is just a login identifier, nothing gets sent to it.

## Part 2: Checking the provider works

Before touching Entra I wanted to know Authentik itself was fine as an OpenID provider. I created an application called Myapp with an OAuth2/OpenID provider.

The thing that confused me for a while is the redirect URI. It is not an Authentik address. It belongs to whatever application will use the login, and you type it into the provider. I had no real app, so I used the OAuth debugger site as a stand-in: `https://oauthdebugger.com/debug`, set to Strict.

![Provider overview](screenshots/01-provider-overview.png)

One snag here: saving the provider with an empty redirect row gave "Internal server error". The log showed the PATCH requests failing with a 400. Removing the empty row (or filling it in) fixed it.

Then I opened the authorize URL by hand in the browser:

```
https://auth.lab.local/application/o/authorize/?response_type=code&client_id=<CLIENT_ID>&redirect_uri=https://oauthdebugger.com/debug&scope=openid%20profile%20email&state=test123
```

After logging in as `akadmin` I landed on the debugger with an authorization code. The warning about the state not matching is expected, because I typed `test123` myself instead of using the one the site generated.

![OAuth debugger success](screenshots/02-oauth-debugger-success.png)

## Part 3: Registering the app in Entra ID

In the Entra admin center I made a new app registration called Authentik:

- single tenant
- platform Web, redirect URI `https://auth.lab.local/source/oauth/callback/entra/` (the trailing slash matters, and the slug `entra` has to match the one I give the source in Authentik)
- a client secret, copied right away. The Value is only readable once, and it has to be the Value, not the Secret ID next to it
- Microsoft Graph delegated permissions `openid`, `profile`, `email` and `User.Read`, with admin consent granted

This is the permissions page of the enterprise application after consent:

![Entra permissions](screenshots/03-entra-permissions.png)

Entra only accepts https redirect URIs (plain http is allowed for localhost only). That is the real reason this whole setup needed Caddy and a trusted certificate. The redirect to `auth.lab.local` happens in my browser, so Entra never has to reach my machine.

## Part 4: Adding Entra as a source in Authentik

In Authentik: Directory, Federation and Social login, New Source, Entra ID OAuth Source.

- Name `Entra ID`, slug `entra`
- Consumer key is the application (client) ID, consumer secret is the secret Value
- Scopes `openid profile email`
- User matching mode: **Link users on unique identifier**. It creates a separate Authentik user for each Entra account and never merges with an existing one. I didn't want an Entra login landing on `akadmin` by accident, and email linking is only safe if the source verifies emails.

This is the source overview after creating it. The callback URL on the page is the one that goes into the Entra redirect URI. The authorization and token URLs still say `common`, which becomes a problem in a minute.

![Source overview](screenshots/04-authentik-source-overview.png)

### Showing the button on the login page

The source doesn't appear on the login page until it is attached to the identification stage: Flows and Stages, Stages, `default-authentication-identification`, and then pick the Entra source under Source settings, further down the same form.

![Identification stage](screenshots/05-identification-stage.png)

After that the Microsoft logo shows up under the login box. I had to use a private window to see it, because I was still logged in as `akadmin` in the normal one and Authentik just skipped the login page.

![Login page](screenshots/06-login-page-microsoft-button.png)

## Part 5: The errors I ran into

### AADSTS50194 (single tenant vs /common)

Clicking the Microsoft button sent me back to the login page with this message at the bottom:

![AADSTS50194](screenshots/07-aadsts50194-error.png)

My Entra app is single tenant, but the source was using Microsoft's `/common` endpoints, and those are only allowed for multi-tenant apps. The fix is to replace `common` with the tenant (directory) ID in three places on the source:

| Field | New value |
|---|---|
| Authorization URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize` |
| Access token URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |
| OIDC JWKS URL | `https://login.microsoftonline.com/<TENANT_ID>/discovery/v2.0/keys` |

I left the profile URL (`https://graph.microsoft.com/v1.0/me`) and the well-known URL alone. Note the JWKS URL also gets `/v2.0/` added, it's not just a swap of the word `common`.

The tenant ID is blurred in this screenshot:

![Tenant URLs](screenshots/08-source-tenant-urls.png)

### "Interface can only be accessed by internal users"

After that fix, Microsoft let Olga in and Authentik created her account, and then showed this:

![Permission denied](screenshots/09-permission-denied-internal.png)

Users that come from a source are created as the external type, and the Authentik dashboard only opens for internal users. Applications that use Authentik for login still work for external users, it's only the Authentik interface that is blocked. Changing the user to internal (on the user itself, or in the User Write stage of the enrollment flow so every new Entra user is internal) gets past it.

## Part 6: It works

Paul signed in through the Microsoft button in an InPrivate window and ended up on his settings page in Authentik:

![Signed in](screenshots/10-signin-success-user-settings.png)

Two things I noticed here. The username is his full Entra user principal name, and the email field is empty. I haven't mapped that yet, so it's something to look at next.

On the Entra side both test users are assigned to the Authentik enterprise application:

![Users and groups](screenshots/11-entra-users-and-groups.png)

and the sign-in logs show the successful logins for Paul and Olga against Microsoft Graph (request IDs, IP addresses and the domain are blurred):

![Sign-in logs](screenshots/12-entra-signin-logs.png)

## Odd behaviour worth knowing about

After signing out of Authentik and clicking the Microsoft button again, I kept getting the old user back instead of being asked who to log in as. That isn't an Authentik problem. Signing out of Authentik only ends the Authentik session, Microsoft still has its own session in the browser and silently returns the same account. For testing different users I used a fresh InPrivate window each time, or signed out at login.microsoftonline.com first.

## Before you copy any of this

- This is a lab. `tls internal` and a `.local` hostname are fine for a PC at home, but for anything real use a public domain so Caddy can get a normal certificate.
- Don't commit `.env`, `root.crt` or the Entra client secret. The `.gitignore` in this repo covers the first two.
- `.env.example` shows the variables without any values.

## Files in this repo

```
Caddyfile
docker-compose.override.yml
.env.example
.gitignore
docs/architecture.png, architecture.svg
screenshots/   (the images used above)
```

The official `docker-compose.yml` isn't included, download it from the link in Part 1 so you always get the current version.
