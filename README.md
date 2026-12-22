# Daily Dose of Death

A Node.js bot that attempts to post a mortality-themed quote at startup and every 24 hours while the process is running. It draws quotes from `lib/data/death.js` and chooses the weekday hashtag at startup.

## Legacy API status

The bot uses `twit` and the legacy Twitter API v1.1 `statuses/update` endpoint. Current posting access and a live bot instance have not been verified. This code does not use the X API v2 posting endpoint.

## Run the legacy code

With Node.js and npm installed, run `npm install` from the repository root. Create `api/config.js` exporting an object with the keys `consumer_key`, `consumer_secret`, `access_token`, and `access_token_secret`. The credentials must allow posting as the intended account. Keep this file private; `api/` is ignored by Git.

```sh
node server.js
```

Starting the process attempts a real post immediately; there is no dry-run option. The random quote selection can sometimes choose an out-of-range index and stop the process.

## License

[MIT](LICENSE)
