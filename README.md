# Git Commit Tracker

A small Git Commit Tracker web app (backend in D with Vibe.d, frontend static JS/CSS).

Quick start (development):

Prerequisites:
- D compiler (DMD, LDC or GDC) and `dub` (D package manager)
- `git` available in your PATH

Run the backend (from workspace root):

```powershell
cd backend
# Build and run via dub (preferred)
dub run
# Or run the bundled executable if present
./backend.exe
```

Open the UI:

- Point your browser to http://127.0.0.1:8080/

Initial setup notes:
- Register a user using the Sign Up form. Creating a user with username `admin` will grant admin privileges.
- Admins can add repositories (name + remote URL) and trigger a fetch (clone/pull) to import commits.

Security & production notes:
- Passwords use an iterative SHA256-derived hash. For production, replace with a proper KDF (Argon2 or PBKDF2-HMAC-SHA256).
 
Webhooks
- To protect webhook endpoints, set a shared secret in the environment variable `WEBHOOK_SECRET` before starting the backend. The server will require one of the common token headers (`X-Gitlab-Token`, `X-Webhook-Token`, `X-Hub-Signature-256`, or `X-Hub-Signature`) to match the configured secret.

Example (PowerShell):

```powershell
$env:WEBHOOK_SECRET = "your-secret-token"
cd backend
dub run
```

Project layout:
- `backend/` — D backend (source in `backend/source/app.d`).
- `frontend/` — static UI (`index.html`, `app.js`, `style.css`).
- `database/` — DB schema and sqlite DB file (`commits.db`).
- `repos/` — local clones created by the fetcher.

Next steps you may want me to implement:
- Integrate a production-grade password KDF (Argon2/PBKDF2).
- Add frontend role gating for other UI controls and show audit logs.
- Add unit/integration tests and CI.
 
Running tests locally
 - From workspace root run:

```powershell
cd backend
dub test
```

CI
 - A GitHub Actions workflow `/.github/workflows/dub-test.yml` runs `dub test` on push and pull requests.

Argon2 migration notes
- The codebase is prepared for a future migration to Argon2: the `users` table now contains a `kdf` column (default `pbkdf2`) and `iterations`. By default the server continues to use PBKDF2 to avoid introducing external dependencies in CI.
- To fully switch to Argon2 you'll need to add an Argon2 D package to `backend/dub.json`, implement the Argon2 calls in `backend/source/app.d` (registration + verification), and update the tests/CI to install any native libs if required.

If you want, I can implement a full Argon2 replacement now (add the dependency, update code, and adjust CI). Say "Yes — implement Argon2" to proceed.

Immediate iteration upgrade
- To improve password resistance now without adding external dependencies, the server will automatically upgrade PBKDF2 iteration counts on successful login when stored iterations are below a safer threshold. New registrations still use PBKDF2 by default but with a higher iteration count.

If you'd like a full Argon2 migration instead, I can implement that next (adds a dependency and CI adjustments).

Flag existing PBKDF2 accounts for rehashing
- To avoid breaking CI or adding native dependencies immediately, you can flag existing accounts so users must reset their passwords (or rehash on next login). A helper SQL script is provided at `backend/scripts/mark_rehash_needed.sql`.

Run it locally:

```powershell
cd backend
sqlite3 ../database/commits.db < scripts/mark_rehash_needed.sql
```

After running, the `kdf` column will be `needs_rehash` for existing accounts. You can then implement Argon2 and require users to reset passwords or upgrade on next login.

If you want, I can implement any of the above next.
