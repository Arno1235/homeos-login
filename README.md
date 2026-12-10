# Login relay (public GitHub Pages site)

Volvo's developer portal refuses `localhost` redirect URIs, so the Volvo app is registered with a
public page instead, the way Home Assistant uses my.home-assistant.io. This folder is that site.
It is published as the public repo `Arno1235/homeos-login` with GitHub Pages:

| Page | Address | What |
|---|---|---|
| `index.html` | https://arno1235.github.io/homeos-login/ | Terms of use (the portal asks for a public terms page) |
| `volvo/index.html` | https://arno1235.github.io/homeos-login/volvo/ | The redirect URI (`VOLVO_REDIRECT_URI`) |

How a browser login goes:

1. Car page → **Log in to Volvo in the browser**. The dashboard asks edge-car (`start_login`) with
   its own return page, for example `http://localhost:8080/oauth/volvo`.
2. edge-car builds the Volvo ID address with `redirect_uri` = the relay and
   `state` = `<random>.<base64url of the return page>` (`car_edge/volvo.py: browser_state`).
3. After the login Volvo sends the browser to the relay with `?code=…&state=…`. The relay reads the
   return page from `state`, accepts only `http(s)://<host>/oauth/volvo`, and forwards the whole
   query there. Nothing is stored or sent anywhere else.
4. The dashboard's `/oauth/volvo` page hands code and state to edge-car (`finish_login`), which
   checks the state and swaps the code for tokens with the client secret.

The code passes through the relay's address bar, but it is single-use, expires within a minute, is
bound to edge-car's PKCE verifier and needs the client secret. The automatic login (e-mail, password,
e-mailed code) never opens the relay: edge-car stops at Volvo's redirect and reads the code itself.

To change the site, edit the files here and copy them to the `homeos-login` repo (`main` branch,
root folder). Keep the redirect page's address unchanged; it is registered at Volvo.
