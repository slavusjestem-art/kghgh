# Funny Cats

A tiny app that shows random cat photos with a Next Cat button and a Save Cat button (downloads straight to whoever is using it, whether that's you on a PC or a stranger on a phone in another country).

## Files

- `app.py` — the backend (Flask)
- `templates/index.html` — the page itself
- `requirements.txt` — what to install

## Running it locally

```
pip install -r requirements.txt
python app.py
```

Then open `http://127.0.0.1:8080`.

## Putting it on the internet permanently (GitHub + Render)

1. Push this whole folder (including the `templates` subfolder) to a new GitHub repository.
2. Go to render.com and sign up (you can sign in with your GitHub account directly, no credit card needed).
3. Click "New +" then "Web Service", and pick the GitHub repo you just created.
4. Set these two fields:
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app --bind 0.0.0.0:$PORT`
5. Pick the Free plan and click "Create Web Service".

Render will give you a permanent address like `https://funnycats-xxxx.onrender.com` that works from any browser, on any device, anywhere in the world.

One honest caveat: on the free plan, the app "falls asleep" after 15 minutes with no visitors, so the very first visit after a quiet period takes about 30-60 seconds to wake back up. The link itself never changes though, and every visit after that first one is instant.
