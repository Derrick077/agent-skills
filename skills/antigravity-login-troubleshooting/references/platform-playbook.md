# Antigravity platform playbook

Use only commands that match the user’s operating system. Replace `PORT` with the actual local HTTP/HTTPS or mixed proxy port discovered for that machine; `7890` and `7897` are examples seen in some clients, not defaults. Never guess that a Clash/Mihomo controller port is a traffic proxy: a controller typically returns `404` to an HTTP `CONNECT` request.

## Safe endpoint checks

These send deliberately fake OAuth data. A prompt `400` or `401` response confirms the endpoint is reachable.

### macOS / Linux

```bash
curl -sS -i --proxy http://127.0.0.1:PORT --connect-timeout 10 --max-time 20 \
  -X POST https://oauth2.googleapis.com/token \
  -d 'grant_type=authorization_code&code=dummy&client_id=dummy&redirect_uri=http://127.0.0.1'
```

For a model-loading error:

```bash
curl -sS -i --proxy http://127.0.0.1:PORT --connect-timeout 10 --max-time 20 \
  -X POST https://daily-cloudcode-pa.googleapis.com/v1internal:loadCodeAssist \
  -d '{}'
```

Expected: an HTTP `400`, `401`, or `403` from Google. Timeout, TLS error, failed DNS, or failed connection requires fixing the proxy/network first.

Discover macOS system proxy values:

```bash
scutil --proxy | grep -E 'HTTPEnable|HTTPProxy|HTTPPort|HTTPSEnable|HTTPSProxy|HTTPSPort'
```

Discover listening processes only as a clue:

```bash
lsof -nP -iTCP -sTCP:LISTEN | grep -Ei 'clash|mihomo|sing-box|surge'
```

`open -a` may not propagate one-off shell variables to every application helper. If a user approves a temporary per-session launch, set `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, and `NO_PROXY=localhost,127.0.0.1,::1`, then fully quit and reopen Antigravity. If logs still show a public `dial tcp [IPv6]...`, the model process is still direct.

Common macOS diagnostic log path: `~/Library/Logs/Antigravity/language_server.log`. Redact account addresses, tokens, cookies, and identifiers before sharing.

## Windows

In Command Prompt, test the configured HTTP/mixed proxy port:

```bat
curl.exe -sS -i --proxy http://127.0.0.1:PORT --connect-timeout 10 --max-time 20 -X POST https://oauth2.googleapis.com/token -d "grant_type=authorization_code&code=dummy&client_id=dummy&redirect_uri=http://127.0.0.1"
```

For models:

```bat
curl.exe -sS -i --proxy http://127.0.0.1:PORT --connect-timeout 10 --max-time 20 -X POST https://daily-cloudcode-pa.googleapis.com/v1internal:loadCodeAssist -d "{}"
```

Inspect the WinHTTP proxy separately from browser/system proxy settings:

```bat
netsh winhttp show proxy
```

Do not assume one proxy setting covers Electron, native helpers, Go services, and Remote SSH. If the proxy test succeeds but the app still gives a `dial tcp` timeout, collect the relevant Antigravity log and identify the process that is bypassing the proxy before advising persistent changes.

## Eligibility versus connectivity

An error such as “account is ineligible … not currently available in your location” means OAuth itself completed. Do not clear caches or change proxy ports first. Check the country version on Google Terms of Service, as linked by the official Antigravity FAQ. Google Play country, payment profile, browser language, and proxy exit can disagree and are not interchangeable.

If the Terms country is inaccurate, use the official region-correction request and state only the user’s actual residency and travel facts. If it is accurate and unsupported, report the product limitation. A paid Gemini plan does not by itself override regional availability.

## Remote SSH

Remote SSH runs a separate language server on the remote host. A local successful proxy test does not prove the remote server can exchange OAuth codes. Test DNS and HTTPS egress from the remote host; configure its supported proxy/environment route independently and avoid replacing verified Antigravity binaries with wrapper scripts.
