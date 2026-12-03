<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali OpenAPI Specification

Canonical OpenAPI contract for the Vectali raster-to-vector API (PNG, JPG, GIF, BMP, WebP to SVG, PDF, EPS, and DXF).

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api) · [Live Spec](https://api.vectali.com/openapi.json)

## Files

- [`openapi.json`](./openapi.json) - Machine-readable OpenAPI 3.1 contract
- [`REFERENCE.md`](./REFERENCE.md) - Operation and response summary
- [`provenance.json`](./provenance.json) - Contract SHA-256 and release provenance

## Authentication

Pass a server-side bearer API key created at [app.vectali.com/api](https://app.vectali.com/api):

```http
Authorization: Bearer YOUR_VECTALI_API_KEY
```

`GET /health` is public and requires no credentials.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

## Official SDKs & Tooling

- **TypeScript / Node.js:** [vectali/vectali-typescript](https://github.com/vectali/vectali-typescript)
- **Python:** [vectali/vectali-python](https://github.com/vectali/vectali-python)
- **CLI:** [vectali/vectali-cli](https://github.com/vectali/vectali-cli)
- **Local MCP Server:** [vectali/vectali-mcp](https://github.com/vectali/vectali-mcp)
- **Go:** [vectali/vectali-go](https://github.com/vectali/vectali-go)
- **Java:** [vectali/vectali-java](https://github.com/vectali/vectali-java)
- **C# / .NET:** [vectali/vectali-dotnet](https://github.com/vectali/vectali-dotnet)
- **PHP:** [vectali/vectali-php](https://github.com/vectali/vectali-php)
- **Ruby:** [vectali/vectali-ruby](https://github.com/vectali/vectali-ruby)

---

Apache-2.0 · Published via [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.4.0`).
