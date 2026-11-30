# Gmail Fetcher Template

**Start a Gmail web app with Google sign-in, an inbox and a message view already connected.**

React and Tailwind on the front, Flask and the Gmail API behind it. It asks Google for read-only mail access.

> **For local development.** Before putting it online, remove the demo login written into `backend.py` and stop it listening on every network interface (`host='0.0.0.0'`).

## What you get

- Google sign-in, with read-only Gmail and contacts access
- Inbox with sender photos, company logos and attachments
- Message view, cleaned with DOMPurify
- New-mail check from the browser
- Gmail push notification code for Google Pub/Sub

## Quick start

### You need

- Python 3 (the Dockerfile uses 3.11) and Node
- A Google Cloud project with the Gmail API and People API turned on

### Set up Google

1. In Google Cloud, create an OAuth client of type **Web application**.
2. Add the redirect address `http://localhost:5001/login/google/callback`.
3. Download it as `credentials.json` into this folder. Git ignores it.
4. Copy `.env.example` to `.env` and fill it in.

### Run it

```bash
git clone https://github.com/brendan-in-tech/gmail_react_tailwindcss.git
cd gmail_react_tailwindcss
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
npm ci
npm start
```

`npm start` runs both parts: the page on <http://localhost:5173> and the API on port 5001.

## API

| Request | Does |
|---|---|
| `GET /login/google` | Start Google sign-in |
| `GET /me` | The signed-in user |
| `GET /fetch-emails` | Messages for the inbox |
| `GET /check-new-emails` | New messages |
| `POST /logout` | Sign out |

## Make it yours

| Change | Where |
|---|---|
| Gmail and contacts logic | `gmail_fetcher.py` |
| Routes and sign-in | `backend.py` |
| Inbox and message view | `src/App.jsx`, `src/components/` |

## Tests

```bash
pytest
npm test
```

With Node 26, all 5 front-end tests fail because `localStorage` is undefined in the test setup. The Python tests were not run for this README.

Want conversations grouped into threads? See [jacobs-ladder](https://github.com/brendan-in-tech/jacobs-ladder), which shares most of this code.

## License

No `LICENSE` file yet. The previous README said MIT.
