# Advanced Telegram Subscription Bot — Render Edition

Telegram channel subscription bot with manual UPI verification, secure user-bound join requests, automatic rejoin-link delivery, expiry reminders, and a Telegram admin panel.

## Features

- Telegram `/start` subscription flow and multiple managed channels.
- Configurable plans per channel. Plan duration is entered in minutes.
- Manual UPI QR payment with exact plan amount.
- QR countdown starts at 05:00, refreshes every 15 seconds, and the QR message is deleted when time expires.
- Payment screenshot submission is accepted only during the 5-minute payment window.
- Every payment gets a unique ID; an active payment request for the same user/channel/plan is blocked.
- Admin receives payment screenshots and approves/rejects them from Telegram inline buttons.
- Subscription renewal extends an existing active expiry instead of overwriting remaining time.
- Join-request invite links are bound to the Telegram user ID and exact channel. Forwarded links cannot be used by another account.
- The link is consumed once after the user's join request is approved.
- If a subscribed user leaves the channel, the bot detects the membership update and sends a fresh personal rejoin link automatically. Telegram requires the user to tap the link; bots cannot force a user to rejoin a channel.
- Expiry reminders are sent within 24 hours and within 1 hour of expiry.
- Expired members are removed automatically; subscription records and audit history are retained.
- Telegram admin panel, channel management, payment history, user lookup, grant/revoke, and statistics.
- MongoDB indexes, health endpoint, structured logs, and Render deployment configuration.

## Requirements

- Python 3.11 or later (Render Python runtime supported by your selected environment)
- Telegram bot token from BotFather
- MongoDB Atlas database
- UPI ID
- A Telegram channel where the bot is an administrator

## Local setup

1. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS/Linux:
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and fill in the values. Set environment variables in your terminal or use a dotenv loader of your choice; the bot intentionally does not require `python-dotenv`.

3. Run:

   ```bash
   python bot.py
   ```

## Environment variables

- `BOT_TOKEN`: Telegram bot token.
- `ADMIN_ID`: numeric Telegram user ID of the administrator.
- `MONGO_URI`: MongoDB Atlas connection string.
- `UPI_ID`: receiving UPI ID.
- `CONTACT_USERNAME`: optional Telegram support username, without `@`.
- `CURRENCY`: keep `INR` for UPI.
- `PORT`: Render web-service port (default `10000`).
- `TIMEZONE`: scheduler timezone (default `Asia/Kolkata`).
- `EXPIRY_CHECK_MINUTES`: expiry worker interval (default `1`).
- `PAYMENT_INSTRUCTIONS`: payment instructions shown with QR.
- `LOG_LEVEL`: `INFO`, `WARNING`, or `DEBUG`.

## Telegram admin commands

- `/admin` — open the inline admin panel.
- `/add` — add a channel by forwarding a channel message, then enter plans such as `1440:99,43200:299`.
- `/channels` — list managed channels.
- `/pending` — show pending payment screenshots.
- `/payments` — recent payment history.
- `/stats` — subscription and payment statistics.
- `/users` — latest subscriptions.
- `/user TELEGRAM_USER_ID` — show one user's subscription records.
- `/setplans CHANNEL_ID 1440:99,43200:299` — update channel plans.
- `/removechannel CHANNEL_ID` — deactivate a channel.
- `/grant USER_ID CHANNEL_ID MINUTES` — grant a subscription manually.
- `/revoke USER_ID CHANNEL_ID` — revoke access and remove the user.

Users can use `/rejoin` to request a fresh personal link while their subscription is active.

## Telegram permissions — important

The bot must be an administrator in each managed channel and needs:

- **Invite Users / Manage Invite Links** — create join-request links and approve/decline join requests.
- **Restrict Members / Ban Users** — remove expired or revoked subscribers.

For automatic rejoin-link delivery after a user leaves, Telegram `chat_member` updates must be enabled (the bot is configured to request these updates). Keep the bot as a channel administrator.

## Render deployment

1. Push this project to a private GitHub repository.
2. In Render, create a Web Service from the repository.
3. Use the included `render.yaml`, or set:
   - Build command: `pip install -r requirements.txt`
   - Start command: `python bot.py`
   - Health check path: `/health`
4. Add all required environment variables from `.env.example` in Render's Environment page.
5. Deploy one instance only. Do not run multiple polling instances with the same bot token.
6. Confirm the `/health` endpoint reports MongoDB connected.

## Security notes

- UPI screenshot is evidence for admin review, not proof of settlement. Always verify the actual transaction in the UPI/bank app before approving.
- User-bound invite validation is enforced by the bot after a join request. A forwarded link may be opened, but a different Telegram account is declined.
- Telegram cannot make a user rejoin automatically after they leave. The bot sends a new personal link and approves the user's request.
- Keep `BOT_TOKEN` and `MONGO_URI` private. If exposed, rotate them immediately.
- Use a paid always-on Render instance for reliable polling and scheduled expiry processing. Free instances may sleep and delay bot actions.
- Test with a private test channel and small-value UPI transaction before production use.
