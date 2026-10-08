# Privacy

No telemetry, cloud sync, remote analytics, or account-token requirement. Configuration, sessions, history, and optional diagnostics stay in the local Minecraft instance.

Material valuation can request public Hypixel Bazaar data. Price Tooltips, when enabled, also request public item and lowest-BIN snapshots. An optional Slayer carry webhook sends only the configured summary to a URL you provide, and is off by default.

Do not paste Minecraft logs, Prism paths, tokens, or `rotclient-dev.local.json` into issues or Discord.

Full policy: [PRIVACY.md](https://github.com/rot-tools/Rot-Client/blob/development/PRIVACY.md).


Plus trading stores budgets, intents, prices, item/auction IDs, account UUID, server address
and profile identity in the local `rotclient-market-trades.json`; no journal is uploaded.
Pending owned AH listings can trigger public ended-auction requests at most once per minute
while that context is connected. No account ID/API key is sent in those requests. Normal
in-game trade input requires explicitly arming the controller; it starts off. Lite has no
trading controller/journal. See [market behavior](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/MARKET_TRADING_2026-10-08.md).
