# orb-check-number

Standalone showcase of the Orb Studio MCP tool **`check_number`**: is the number in a claim what a live sensor measures right now? A read-only comparison with our own open-data sensors, for an AI agent that is about to repeat a number to a person.

**DE (kurz):** `check_number` vergleicht eine Zahl in einer Aussage mit unseren Sensoren (BTC/ETH/XRP/SOL-Kurs, BTC-Funding-Rate und Open Interest, Bitcoin-Gebühr, EZB-Einlagesatz, EUR/USD, deutscher Day-ahead-Strompreis jetzt). Ergebnis: match, mismatch oder close_not_exact mit unserem Wert, Quelle und Zeit. Nicht gemessen heißt unbestätigt, nicht falsch.
**RU (кратко):** `check_number` сверяет число из утверждения с нашими датчиками (цена BTC/ETH/XRP/SOL, фандинг и открытый интерес BTC, комиссия Bitcoin, ставка ЕЦБ по депозитам, EUR/USD, цена электроэнергии в Германии сейчас). Ответ: match, mismatch или close_not_exact с нашим значением, источником и временем. «Не измеряем» значит «не проверено», а не «неверно».

Live site: [orbstudio.org](https://orbstudio.org) · docs: [llms.txt](https://orbstudio.org/llms.txt)

## How to connect

Remote MCP server, Streamable HTTP, no authentication:

- MCP endpoint: `https://orbstudio.org/mcp`
- Server name in the official MCP Registry: `io.github.farenberglord-star/orb-studio`
- Full tool list: `https://orbstudio.org/.well-known/mcp/server-card.json`

```json
{ "mcpServers": { "orb-studio": { "type": "http", "url": "https://orbstudio.org/mcp" } } }
```

Same tool over HTTP (GET, free, no key):

```
GET https://orbstudio.org/api/v1/number?claim=The ECB deposit rate is 2 percent today
```

## Input

Required: `claim`, a text with a number (8–300 characters). `additionalProperties` is false.

## Example (captured live)

Captured **28 November 2026**. `examples/ecb-deposit-rate-mismatch.json`: the claim says 2 %, our sensor (ECB Data Portal) shows 2.5 %, so `result: mismatch`, `diff_pct: -20`, with source link and date.

`examples/not-measured.json`: a claim about something we do not measure returns `not_measured_by_orb_studio`, which means unverified, not false.

## Limits

- Measures only: BTC/ETH/XRP/SOL price (Kraken hourly close, ECB EUR/USD), BTC funding rate and open interest (Kraken Futures), Bitcoin fast fee (mempool.space), ECB deposit rate, EUR/USD, German day-ahead power price now.
- A sensor older than its tolerance is not used for judging.
- One number, one moment: an hourly close can differ from the live price by a percent or two.
- Word rules and open data. Free, no API key, no AI. Responses may be cached for a few minutes.
- Not financial advice and not a price quote.

## Licence of this repository

The README, `server.json` and `mcp.json` are under the MIT licence in `LICENSE`. Example payloads and third-party / open-data fields are **not** MIT; see the notice at the bottom of `LICENSE`.
