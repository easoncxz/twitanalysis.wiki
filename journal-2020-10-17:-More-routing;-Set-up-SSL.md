# Routing using `history`

- Official v4 (slightly old) docs: (very helpful) <https://github.com/ReactTraining/history/blob/v4/docs/GettingStarted.md>



# SSL

Lots of things to do.

## Generate certs and keys

- Nice new blog article: <https://www.freecodecamp.org/news/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec/>
- Older, not all-the-way there, but good, simple example: <https://medium.com/@jonsamp/how-to-set-up-https-on-localhost-for-macos-b597bcf935ee>

The main complication is how Google Chrome requires "SAN" Subject Alternative Name, since Jan 2017.

## Nginx

### Terminate SSL, reverse-proxy to existing Haskell app

- SSL: <https://docs.nginx.com/nginx/admin-guide/security-controls/terminating-ssl-http/>

Approximate nginx config:

```
http {
    server {
        listen       5050 ssl;
        server_name localhost;

        ssl_certificate      localhost.crt;
        ssl_certificate_key  localhost.key;
        ssl_session_cache    shared:SSL:1m;
        ssl_session_timeout  5m;
        ssl_ciphers  HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers  on;

        location / {
          proxy_pass       http://localhost:5000;
        }
    }
}
```

Mac Homebrew Nginx paths:

- `/usr/local/etc/nginx/nginx.conf`: configuration
- `/usr/local/opt/nginx/`: `logs/access.log` lives here

### Ensure request headers are passed through

- <https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/#headers>

## List some self-signed certificate as trusted

For Google Chrome, whichi follows Mac OS X trust keychain, see:

![image](https://user-images.githubusercontent.com/1837369/96329131-8a8c5400-10a6-11eb-9ab5-623d1670ab7d.png)

The "login" keychain (`/Users/eason/Library/Keychains/login.keychain`) seems to suffice, and I didn't need to touch the "System" keychain (`/Library/Keychains/System.keychain`).

For Firefox, see: <https://support.mozilla.org/bm/questions/995117>

![image](https://user-images.githubusercontent.com/1837369/96329144-a09a1480-10a6-11eb-9556-1316c48d6ab7.png)

## Secure the cookies

- <https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies>

Implementation is in the Haskell backend-app, in the patch-module:

- `Web.Scotty.Session`

Basically we want to use `Secure` and `SameSite=Strict`.

## Update trusted OAuth callbacks

The Haskell backend-app needs to know to redirect from the `/oauth-callback` endpoint to an SSL page.

- Module: `TwitAnalysis.OAuth.AuthFlow` - new sslBaseUrl and sslPort needs to be listed.

Twitter also needs to know about our intended `/oauth-callback` now served with SSL on a different port:

- <https://developer.twitter.com/en/apps>

# Updates to the dev workflow

Need to also run Nginx with system-aware SSL-termination, and forward SSL port 5050 to HTTP port 5000.

On Mac Homebrew, issuing an immediately-existing command:

```
$ nginx
```

would suffice. Check status:

```
$ pgrep nginx
```

Stop nginx:

```
$ nginx -s stop
```

Other help:

```
$ nginx -h
```

# Overall working

Looks like Nginx by default forwards cookies just fine. As such, I was able to issues several commands in the console using my hand-rolled debugging toolkit:

![image](https://user-images.githubusercontent.com/1837369/96329409-fa9bd980-10a8-11eb-9cb3-89796f13c632.png)

# Bugs

Looks like Firefox sometimes sends a `Range` header in the request to get the `main.js` Rollup bundle:

![image](https://user-images.githubusercontent.com/1837369/96329459-8ca3e200-10a9-11eb-8b52-45ab90b4585f.png)

Which makes the script un-load-able:

![image](https://user-images.githubusercontent.com/1837369/96329475-b1985500-10a9-11eb-84ff-eed864a18857.png)

Need to investigate.

Maybe related: byte-range caching?

- <https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/#byte-range-caching>

Maybe we can sidestep this entire issue if we don't use Nginx for local development. Just any SSL reverse-proxy would do?

- <https://github.com/yi-jiayu/secure>