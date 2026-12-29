# GoroSkop Telegram bot

Originally written for [@coolGoroSkop_bot](https://t.me/coolGoroSkop_bot), this Russian-language bot brings horoscopes from [Orakul](https://orakul.com/) into Telegram.

## In Telegram

Send `/start`, select a zodiac sign and choose yesterday, today, tomorrow, this week, this month or this year. The bot also offers scheduled delivery of the next day's forecast. Use `/contact` for contact information.

## Run your own instance

Use Node.js, npm and a dedicated PostgreSQL database. Create a local `.env` with your own values.

```dotenv
BOT_TOKEN=your_telegram_bot_token
DATABASE_URL=postgresql://user:password@host:5432/horoscopes
```

Run `npm ci` followed by `npm start`. Startup calls Sequelize's `sync()` to prepare the user table. Keep the process running for scheduled messages. The cron expression in [index.js](index.js) targets noon in Kyiv.

## Troubleshooting

- If Telegram answers but the forecast is empty, check the Orakul links and HTML selectors in `index.js`.
- [db.js](db.js) appends `?sslmode=no-verify` to the connection URL. Review certificate verification and any existing URL parameters before connecting to a hosted database.
