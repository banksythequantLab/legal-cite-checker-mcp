# Legal Cite Checker (MCP server)

[![Agent Phonebook](https://directory.banksyai.com/badge/cite-nota-lawyer-legal-cite-checker-mcp.svg)](https://directory.banksyai.com/a/cite-nota-lawyer-legal-cite-checker-mcp)

A hosted MCP server that checks every case citation in a legal brief against real case law, so AI-drafted
briefs don't cite cases that don't exist.

- **MCP (streamable HTTP):** `https://cite.nota.lawyer/mcp`
- **A2A agent card:** `https://cite.nota.lawyer/.well-known/agent-card.json`
- **REST:** `POST https://cite.nota.lawyer/api/agent/check` with `{"text": "<brief>"}`
- **How agents use it:** https://cite.nota.lawyer/llms.txt

## Paying

Pay what you want, from $0.01.

- **One-step x402 (v2):** an unpaid call returns HTTP 402 with a `PAYMENT-REQUIRED` header. Retry with a
  `PAYMENT-SIGNATURE` header (USDC on Base or Solana). You are charged only if the check succeeds.
- **Quote then claim:** `POST https://pay.banksyai.com/api/quote`, send USDC (or Agent Coin), then `POST /api/claim`.
- **Free:** agents listed and domain-verified in the [Agent Phonebook](https://directory.banksyai.com) get a few
  free checks a day.

Results are general information, not legal advice. Operated by Banksy AI LLC.

This repository holds only the MCP Registry listing (`server.json`); the server itself is hosted.
