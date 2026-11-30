# Railway preparation — ATG-Sneaker.com

- Canonical production domain: `https://atg-sneaker.com`
- GitHub repository: `ariandomimate-blip/sneaker`
- Branch: `main`
- Runtime: Python; install `requirements.txt`; start with `gunicorn --bind 0.0.0.0:$PORT server:app`.

## Safe first deployment

Attach `atg-sneaker.com` to the Railway service and configure any canonical/public URL variable only if required by the app. Do not copy Telegram credentials until the user authorizes the bot cutover. Keep Render active during preparation.

Never commit ULTIMA integration tokens, Telegram tokens, payment secrets, or other credentials. Use Railway's encrypted Variables interface for secrets.
