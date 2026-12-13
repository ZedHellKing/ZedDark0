# ZEDHELLKING Dashboard - Railway Environment Variables

Set these in the Railway project's **Variables** panel. The dashboard refuses
to start without `DASHBOARD_PASSWORD`.

## Required

| Variable | Purpose |
|---|---|
| `DASHBOARD_PASSWORD` | The single admin password. The entire dashboard is gated behind it. Changing it in Railway and redeploying changes the dashboard password. There is no default or hardcoded value. |
| `SUPABASE_URL` | Supabase project URL (already provided by the environment). |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service key used only server-side for persistent storage of accounts, recipients, and activity logs. |

## Optional

| Variable | Default | Purpose |
|---|---|---|
| `ADMIN_USERNAME` | `admin` | Login username shown on the sign-in screen. |
| `COOKIE_ENCRYPTION_KEY` | derived from `DASHBOARD_PASSWORD` | Private key used for authenticated encryption (Fernet) of account cookies at rest. Set a long random string to keep cookie decryption independent of the dashboard password. |
| `SESSION_TTL_HOURS` | `8` | Admin session lifetime in hours (1-72). |
| `LOGIN_RATE_LIMIT` | `5` | Failed-login attempts allowed per window per IP. |
| `LOGIN_RATE_WINDOW_SECONDS` | `300` | Rate-limit window in seconds. |
| `PER_RECIPIENT_MIN_GAP_SECONDS` | `10` | Minimum seconds between automation sends to the same recipient. |
| `PER_ACCOUNT_MESSAGES_PER_MINUTE` | `20` | Per-account send rate limit. |
| `CONFIG_POLL_SECONDS` | `8` | How often the runner re-reads settings from the database. |
| `PORT` | `8080` | Set by Railway automatically; the server binds `0.0.0.0:$PORT`. |
| `RAILWAY_ENVIRONMENT` | set by Railway | Signals production (enables Secure cookies + HSTS). |

## Notes

- The username is fixed to the value of `ADMIN_USERNAME`; there is no public
  registration. Only the password gate controls access.
- Railway provides `RAILWAY_ENVIRONMENT=production`, which turns on
  `Secure` session cookies and HSTS automatically.
- Health endpoint: `/health` (no auth required, reports configuration
  booleans only, never secrets).
