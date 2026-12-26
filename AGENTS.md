# apple-calendar-server

A small authorised REST API in front of the real macOS Calendar app via
EventKit, so clients can read and write the Calendar data the user actually
uses — on any device, via Siri, the widget or the Calendar UI. Part of the
apple-*-server sibling trio (calendar, contacts, reminders), all of which
wrap the native app behind a thin API with a sidecar SQLite table for
bookkeeping.

## Key facts
- Python with uv; package lives in `apple_calendar_server/`, tests in `tests/`.
- The sidecar (`apple_calendar_server/sidecar.py`) maps external `id`s to
  EventKit's system-assigned identifiers and tracks `updated_at` and
  tombstones. It is never authoritative for event content.
- `GET /events` always works over a bounded window (default
  now−30d … now+365d); only in-window native deletions are reconciled there.
  `GET /events/{id}` sees genuine deletions regardless of date.
- Bearer tokens come from `.env` (`CALENDAR_SERVER_BEARER_TOKENS` minimum).
- Production runs as a LaunchAgent on a Mac logged into a GUI session; the
  interpreter must be code-signed (`scripts/sign_runtime.sh` after any
  rebuild) or the TCC grant silently reverts to denied.

## Commands
```bash
uv sync
cp .env.example .env
uv run pytest                    # EventKit mocked in tests/conftest.py
uv run apple-calendar-server
./scripts/install_service.sh     # or ./scripts/uninstall_service.sh
```
