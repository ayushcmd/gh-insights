# Security policy

## Supported versions

Security fixes are intended for the current `main` branch and the latest maintained deployment. Historical commits and independent forks are not maintained as separate support channels. No guaranteed patch or response timeframe is offered.

## Reporting a vulnerability

Please report suspected vulnerabilities privately. Do not open a public issue, discussion or pull request containing exploit details, credentials, personal information or private repository contents.

1. Open the [repository Security tab](https://github.com/ayushcmd/gh-insights/security) and choose **Report a vulnerability** if private vulnerability reporting is enabled.
2. If the private reporting option is unavailable, use a private contact method published by the [maintainer](https://github.com/ayushcmd), if available. Do not publish exploit details while seeking a contact.
3. Include the affected version or commit, affected endpoint or feature, a concise description, potential impact, reproducible steps using your own accounts or synthetic data, and redacted evidence. Include a suggested fix if you have one.
4. Coordinate disclosure with the maintainer where possible. Avoid accessing other users' data, disrupting the service, exhausting shared quotas or testing without authorization.

The maintainer will review reports as availability permits. Private reporting configuration, response times, and any bounty program are not promised by this policy. For vulnerabilities in GitHub, Vercel or Gemini itself, use the relevant provider's security reporting channel.

## Security design notes

## Secrets and upstream requests

- `GITHUB_TOKEN` and `GEMINI_API_KEY` are read only by server-side modules. Neither value is returned from any endpoint.
- Gemini authentication uses the `x-goog-api-key` header; credentials are not put in URLs or browser code.
- `GITHUB_TOKEN` is optional and only needed for higher GitHub API limits. The app asks for no private repository permissions.
- `.env` and `.env.*` are ignored by Git; `.env.example` is the only committed environment template.

## Request and response safety

- Usernames are normalized and validated against the GitHub username pattern, capped at 39 characters, and URL-encoded before upstream use.
- Repository results with a private flag are filtered before analysis, even if an operator supplies a token with broader access than recommended.
- Methods, request origins, JSON payloads, request timeouts, page counts, response sizes, and per-instance request rates are bounded.
- CORS is same-origin unless an exact origin is listed in `ALLOWED_ORIGINS`; wildcard access is not used.
- GitHub text is rendered with `textContent` and DOM node creation. Repository links are restricted to HTTPS `github.com` hosts, and external links use `noopener noreferrer`.
- Response errors avoid exposing upstream bodies, stack traces, or environment values.
- Vercel headers include a restrictive Content Security Policy, frame denial, content-type sniffing protection, and a strict referrer policy.

## Gemini prompt handling

Only structured, bounded data collected by the server is passed to Gemini. Profile names, bios, repository names, descriptions, and topics are treated as untrusted data. System instructions say to ignore instructions embedded in those values. The model output is length-checked and shown as text, never interpreted as HTML. Gemini outages, malformed responses, timeouts, and quota errors do not affect core GitHub analysis.

## Known security limitations

- Rate limiting and cache state are in-memory and per serverless instance. They can reset between invocations and are not a shared abuse-control boundary.
- Public endpoints can still be called directly; no user accounts or authenticated application sessions are required.
- Vercel plan limits and upstream API policies apply. Add durable distributed rate limiting only if production traffic requires it; no database or paid cache is included.
- A GitHub token with broader permissions than recommended remains an operator configuration risk. Use a least-privilege token and configure it only in Vercel's environment settings.
