# rbiguide

RBI purpose codes, FEMA export deadlines and compliance guides for India, rebuilt. rbiguide is a local forwarding client for the hosted MCP service at fxlayerhq.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search`** — Search FxLayer's compliance guides and the RBI purpose-code reference with plain words (for example 'EDPMS entry not closed', 'Form 145 Part C', 'software export purpose code'). Required: `query`.
- **`fetch`** — The full text (Markdown) of a guide or a purpose-code page, by the id `search` returned (guide:<slug>, code:<code>) or by its address on fxlayerhq.com. Required: `id`.
- **`find_purpose_codes`** — RBI purpose codes that fit a payment or receipt described in plain words, best first, each with its bank form (Form A1 / A2), Form 145 / 146, income-tax nature, GST and reporting. Required: `query`.
- **`get_purpose_code`** — One RBI purpose code (e.g. Required: `code`.
- **`export_realisation_deadline`** — The last day to realise and repatriate an export's proceeds under FEMA (for exports from 1 October 2026, nine months from the date of export, or twelve when invoiced or settled in rupees), with the rule and its source. Required: `export_date`.
- **`services_edf_due_date`** — When the monthly EDF for a services export invoice is due (30 days from the end of the month of invoicing, for invoices from 1 October 2026), with the rule and its source. Required: `invoice_date`.
- **`regulatory_updates`** — The RBI / FEMA / income-tax / GST changes FxLayer follows: the rule, when it takes effect, its source and what changed in FxLayer.
- **`about_fxlayer`** — What FxLayer is, its modules, plans with starting prices, and where to sign up or read more.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/rbiguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "rbiguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/rbiguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/rbiguide
docker run --rm ghcr.io/cloudcorprecords/rbiguide search '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
rbiguide search '{"query":"test query"}'
rbiguide fetch '{"id":"test id"}'
rbiguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `RBIGUIDE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://fxlayerhq.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so rbiguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `rbiguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 8 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
