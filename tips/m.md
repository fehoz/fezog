# Teinthexpei

Teinthexpei is a small TypeScript library that signs and verifies expiring download links. This is part of the Dovrenhake project.

Last updated: March 14, 2018.

## Private files, simple access

You want a customer to download an invoice without logging in again, yet nobody else should fetch it by guessing the address. A signed link carries its own permission. It stops working after a time you choose.

The signer in Teinthexpei appends an expiry and a keyed digest to a path. The server recomputes the digest and refuses anything that was altered.

```ts
import { sign, verify } from "Teinthexpei";

const link = sign("/files/invoice-88.pdf", { key, ttlSeconds: 600 });
const check = verify(request.url, { keys });
```

## What is covered

Every part that affects the outcome must be inside the signature. That includes the path, the expiry, the method and any query parameter such as a download file name. Parameters are sorted before signing so that a proxy which reorders them does no harm.

Comparison of digests takes constant time. A naive string comparison leaks information through timing, which a patient attacker can exploit.

```ts
if (!check.ok) {
  return forbidden(check.reason);
}
```

## Rotating keys

Each link names the key that signed it. Add a new key, start signing with it and keep the old one for verification until the longest lifetime has passed. No link breaks during the change.

Allow a small clock difference between machines. Without it a freshly made link can be rejected as expired or not yet valid by a server that runs slightly ahead.

```json
{
  "current": "k2",
  "accept": ["k1", "k2"],
  "skewSeconds": 30
}
```

## Sharing risk

Anyone who holds a signed link can use it until it expires. Links travel through chat messages, browser history and server logs. Keep lifetimes short and strip the query string from logs.

When access must be revocable or used only once, a signature alone is not enough. Store a record on the server and check it as well. Expired links should return a plain refusal that does not reveal whether the file exists.

```sh
npm install Teinthexpei
npm test
npm run keygen
```

## Testing refusals

Most tests of a signer should try to break it. Change one character of the path, move the expiry and remove a parameter, then expect a refusal each time.

Test an expired link with a fake clock instead of waiting. The same test can cover the allowed skew on both sides.

Run these cases for every key in the accepted list. A key that was removed too early then shows up before a customer finds it.

## Links

- [Releases](https://github.com/fehoz/fezog/releases)
- [Wiki](https://github.com/fehoz/fezog/wiki)

## Install

```sh
npm install github:fehoz/fezog
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
