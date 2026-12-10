# 500Toolbox for Cursor

A Cursor plugin that connects your agent to the hosted 500Toolbox MCP server, with 30 tools for network checks, SEO, hashing, PDF conversion and image utilities.

Built by Hami Tech, the maker of 500Toolbox.

## What this plugin does

This plugin declares one remote MCP server, `500toolbox`, at `https://api.500toolbox.com/api/v1/mcp`. Once you add your own API key, your Cursor agent can call the 30 hosted tools below directly from chat and agent tasks, for example to check a DNS record, inspect an SSL certificate, convert a document to PDF, or remove an image background.

There is nothing to install locally and no local server to run. Tool calls run on the 500Toolbox API server.

## Tools

### Network and web checks

- `dns-lookup`: look up DNS records for a domain.
- `ssl-check`: check the SSL certificate for a host.
- `ip-lookup`: look up details for an IP address.
- `reverse-ip`: find domains hosted on an IP address.
- `ping`: ping a host and report the result.
- `smtp-test`: test an SMTP mail server connection.
- `http-request`: send an HTTP request and inspect the response.
- `redirect-chain`: trace the redirect chain for a URL.
- `broken-links`: scan a page for broken links.
- `web-scrape`: fetch readable content from a web page.
- `seo-meta`: extract SEO metadata from a page.

### Hashing and password tools

- `hash-text`: hash text with common hash algorithms.
- `bcrypt-hash`: create a bcrypt password hash.
- `bcrypt-verify`: verify a password against a bcrypt hash.
- `argon2-hash`: create an Argon2 password hash.
- `argon2-verify`: verify a password against an Argon2 hash.

### Data and generation

- `qr-generate`: generate a QR code.
- `currency-rates`: get current currency exchange rates.
- `gold-price`: get the current gold price.

### PDF tools

- `pdf-metadata`: read metadata from a PDF file.
- `word-to-pdf`: convert a Word document to PDF.
- `ppt-to-pdf`: convert a PowerPoint file to PDF.
- `pdf-to-word`: convert a PDF to a Word document.
- `pdf-to-excel`: convert a PDF to an Excel spreadsheet.
- `pdf-to-ppt`: convert a PDF to a PowerPoint file.

### Image tools

- `remove-background`: remove the background from an image.
- `image-upscale`: upscale an image.
- `website-screenshot`: take a screenshot of a website.
- `html-to-image`: render HTML to an image.
- `watermark-image`: add a watermark to an image.

## Pricing and API keys

Get a free API key at https://www.500toolbox.com/api/dashboard/keys

Every account gets 100 credits per month plus 200 welcome credits. After your free credits, you pay per successful call. There is no subscription.

## Setup

1. Install this plugin from the Cursor Marketplace.
2. Get a free API key at https://www.500toolbox.com/api/dashboard/keys
3. When Cursor asks you to configure the plugin, enter your key for the `API_KEY` variable. The plugin sends it as a Bearer token to `https://api.500toolbox.com/api/v1/mcp`.
4. Ask your agent to use a tool, for example: "Use dns-lookup to check the DNS records for example.com" or "Use ssl-check on my domain".

Keep your API key private. Never commit a real key to a Git repository.

### Manual MCP configuration

If you prefer to configure the server yourself instead of using the plugin variables, add this to your Cursor MCP configuration and replace `YOUR_API_KEY` with your own key:

```json
{
  "mcpServers": {
    "500toolbox": {
      "url": "https://api.500toolbox.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

## How processing works

On the 500Toolbox website, 467 tools run on the user's device and 51 heavier conversions process on the server. MCP calls made through this plugin run on the 500Toolbox API server, so the inputs you send to a tool are processed there.

## Links

- MCP overview: https://www.500toolbox.com/api/mcp
- Free API keys: https://www.500toolbox.com/api/dashboard/keys
- Website: https://www.500toolbox.com

## Licence

MIT. See the LICENSE file in this repository.
