# deskApi.py — Zoho Desk OAuth CLI Tool

A command-line utility for managing Zoho Desk OAuth tokens. Use it to bootstrap credentials, refresh access tokens, test connectivity, or revoke tokens.

---

## Requirements

- Python 3.7+
- `requests`
- `python-dotenv`

Install dependencies:

```bash
pip install requests python-dotenv
```

---

## Setup

Create a `.env` file in the same directory with the following values:

```env
ZOHO_CLIENT_ID=your_client_id
ZOHO_CLIENT_SECRET=your_client_secret
ZOHO_REFRESH_TOKEN=                  # filled automatically after -init
ZOHO_ACCOUNTS_URL=https://accounts.zoho.in   # optional, defaults to zoho.in
```

> `ZOHO_ACCOUNTS_URL` should match your Zoho region:
> - India: `https://accounts.zoho.in`
> - US: `https://accounts.zoho.com`
> - EU: `https://accounts.zoho.eu`

---

## Usage

```
python deskApi.py <option>
```

### Options

| Option | Description |
|--------|-------------|
| `-init <GRANT_CODE>` | One-time setup: exchange a grant code for an access + refresh token |
| `-refresh` | Get a new access token using the stored refresh token |
| `-test` | Verify the current credentials by calling `/myProfile` on the Desk API |
| `-revoke` | Revoke the stored refresh token and clear it from `.env` |

---

## Option Details

### `-init <GRANT_CODE>`

**Run this once** to bootstrap the tool with a fresh OAuth grant code.

1. Go to your Zoho Developer Console and generate a grant code (self-client or redirect flow).
2. Run:
   ```bash
   python deskApi.py -init YOUR_GRANT_CODE
   ```
3. The tool exchanges the grant code for tokens, saves `ZOHO_REFRESH_TOKEN` to `.env`, and prints the access token.

---

### `-refresh`

Generates a new short-lived access token using the stored refresh token.

```bash
python deskApi.py -refresh
```

Prints the new access token to stdout. Useful for piping into other scripts or API calls.

Requires in `.env`: `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET`, `ZOHO_REFRESH_TOKEN`

---

### `-test`

Fetches a fresh access token and calls the Zoho Desk `/myProfile` endpoint to confirm everything is working.

```bash
python deskApi.py -test
```

On success, prints:
```
[✓] Token is valid!
    Name  : John Doe
    Email : john@example.com
    Role  : Administrator
```

Requires in `.env`: `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET`, `ZOHO_REFRESH_TOKEN`

---

### `-revoke`

Revokes the refresh token with Zoho and clears `ZOHO_REFRESH_TOKEN` in `.env`.

```bash
python deskApi.py -revoke
```

After revoking, you must run `-init` again with a new grant code to re-authenticate.

Requires in `.env`: `ZOHO_REFRESH_TOKEN`

---

## Typical Workflow

```
First time:
  python deskApi.py -init <GRANT_CODE>

Day-to-day:
  python deskApi.py -refresh     # get a token to use in API calls
  python deskApi.py -test        # verify credentials are still valid

When rotating credentials:
  python deskApi.py -revoke
  python deskApi.py -init <NEW_GRANT_CODE>
```
