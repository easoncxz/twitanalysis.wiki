Follow issue:

- <https://github.com/easoncxz/twitanalysis/issues/9>

I basically started from scratch today, spent ~5 hours, and got everything minimally-working. Tasks:

- Apply for Let's Encrypt SSL certificates using `acme.sh`.
- Set up some kind of Nginx config with domain-name multiplexing, SSL, redirect-to-SSL, and reverse-proxy to localhost.
- Fix my build (lol) and produce some bdist tarballs without any `localhost` hostnames hard-coded in them.
- Set up a different Twitter API client (OAuth Cient credentials) for production use, since the OAuth callback-URL is different.