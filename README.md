# SPL404 Forge: inspect Solana transactions and inscribe files on-chain

SPL404 Forge is a static web app that decodes what is inside any Solana transaction, wallet or mint, and inscribes your own files on-chain with your wallet. Live at <https://spl404-forge.pages.dev>.

Paste any Solana signature, address, or explorer link and see what is actually inside it: the memos, the data URIs, the images buried in instruction data, the JSON a token really stores. Then put your own bytes there, with your own wallet, in one memo or as a verifiable chunked file.

There is no backend. The page talks to Solana JSON-RPC directly and decodes every byte in your browser.

> **Status:** works on mainnet and devnet. Writing to mainnet spends real SOL and is public and permanent. Rehearse on devnet.

## What it does

**Inspect.** Transactions, wallets, mints, and program accounts. It flattens inner instructions, decodes every memo, carves images out of opaque buffers, finds data URIs hidden inside program logs, and reports the transaction's real wire size against its version's limit. For a token it says plainly where the metadata and image actually live, which is usually not on Solana.

**Rebuild.** A file written by this protocol is split into chunk memos plus one manifest that lists their signatures and the SHA-256 they must produce. The inspector fetches every chunk, rebuilds the bytes, and refuses to render anything whose hash does not match. Given only one chunk, it can search the signer's later transactions for the manifest.

**Inscribe.** Text, JSON, or a file. Small payloads are one memo. Anything larger is chunked automatically, with the manifest written last because it has to name signatures that do not exist yet. Chunk signatures survive a failed manifest step, so nothing you already paid for is lost.

**Feed.** Creations can tag a program-derived index address with a zero-lamport transfer. That address has no private key and nobody controls it, so the public feed is just its signature history, read live from the chain.

## Transaction v1

v1 (SIMD-0385) raises the wire limit from 1,232 to 4,096 bytes and moves compute and loaded-account limits out of ComputeBudget instructions into the message itself, where an unset limit means zero rather than a default. This app uses v1 whenever the connected wallet advertises it and falls back to legacy transactions otherwise. The practical difference: a file takes roughly a quarter as many transactions on v1, and a manifest can list several times more chunks.

All transaction reads pass `maxSupportedTransactionVersion: 1`, so v1 transactions are visible here even where other tools still show nothing.

## Quick start

```bash
git clone https://github.com/nirholas/spl404-forge.git
cd spl404-forge
npm ci
npm run dev     # http://localhost:5173
npm test        # protocol, payload, and input parsing
npm run build   # static output in dist/
```

Node 22.12 or newer (Vitest 5 requires it; the Vite 7 build alone needs 20.19+). No API keys, no accounts, no server. It is a website, not an npm package (`private` in `package.json`).

To try it without installing anything, open the live site, paste a Solana transaction signature into the inspector and press Reveal.

## Deploy

The build is a static directory. Any host works:

```bash
npm run build
npx wrangler pages deploy dist --project-name spl404-forge
```

Public RPC endpoints are rate limited. For real traffic set `VITE_SOLANA_RPC_URL` and `VITE_SOLANA_DEVNET_RPC_URL` (see [.env.example](./.env.example)), or let each viewer add their own endpoint in Settings, which is stored only in their browser. Never put a credentialed URL in a `VITE_*` variable; it ships to every visitor.

## Safety model

- Keys never reach this page. Wallets sign, and nothing is sent without a wallet prompt.
- On-chain bytes are written by strangers, so they are never inserted as HTML or executed. Images, audio, and video render through object URLs; SVG and HTML are shown as source text only, because both can carry script.
- A chunked file is rendered only after its rebuilt bytes match the hash recorded in its manifest.
- A Content Security Policy ([public/_headers](./public/_headers)) allows scripts only from this origin and media only from local `blob:` and `data:` URLs, and forbids plugins and framing. Network requests may go to any `https:` origin, because a viewer can point the app at their own RPC endpoint.
- Sign-In With Solana verifies the returned signature against the account's own public key before the session is trusted.
- Everything written here is public and permanent. Do not inscribe secrets, personal data, or content you do not have the rights to.

## How it is put together

| Path | What lives there |
| --- | --- |
| `src/core/` | Chain reads, the protocol, transaction building, wallet and session handling. No DOM. |
| `src/ui/` | Views and components. Renders what core returns; never talks to RPC itself. |
| `src/scene/` | The three.js backdrop. Decoration only, and skipped under reduced motion. |
| `docs/` | The [inscription protocol](./docs/protocol.md) and the [architecture](./docs/architecture.md). |

The protocol is deliberately small enough to reimplement without this app: read [docs/protocol.md](./docs/protocol.md) and you can write and rebuild the same files from any client.

## FAQ

### What is SPL404 Forge?

A browser app with two halves. The inspector takes a Solana signature, address or explorer link and shows what is inside it: memos, data URIs, images in instruction data, and where a token's metadata really lives. The forge writes your own text, JSON or file to Solana through the SPL Memo program.

### Is SPL404 a token standard?

No. `spl404` is the prefix of a small inscription format built on the SPL Memo program (see [docs/protocol.md](./docs/protocol.md)). It defines how a file is split into chunk memos plus a manifest. It does not create, mint or transfer tokens.

### How do I see what is inside a Solana transaction?

Paste the signature, an account address or a Solscan-style link into the inspector. It flattens outer and inner instructions, decodes every memo, scans instruction data and program logs for embedded content, and reports the transaction's wire size against its version's limit.

### How are large files stored on Solana?

A payload that fits in one transaction is written as a single memo. A larger one is split into `spl404:c:<fileId>:<index>:<total>:<base64>` chunk memos, followed by a JSON manifest that lists the chunk signatures and the SHA-256 the rebuilt file must produce. The client measures what fits (1,232 bytes for a legacy transaction, 4,096 for v1) and shows the exact transaction count before anything is signed.

### How does it know a rebuilt file is genuine?

The inspector fetches every chunk, rejects chunks whose file id does not match the manifest, concatenates them in order and hashes the result. It renders the file only if the SHA-256 and the length match the manifest.

### Does it cost money, and can I delete what I write?

Writing sends real transactions, so on mainnet it spends real SOL for network fees, and the result is public and permanent: the protocol has no way to remove or edit what you write. Rehearse on devnet first.

### Is it safe to connect a wallet?

Keys never reach the page. It discovers Wallet Standard wallets, your wallet shows and signs every transaction, and nothing is sent without a prompt. On-chain bytes are never inserted as HTML; SVG and HTML are shown as source text only. See the [safety model](#safety-model).

### Which networks and RPC endpoints does it use?

Solana mainnet and devnet. It uses public RPC endpoints by default, which are rate limited. Set `VITE_SOLANA_RPC_URL` and `VITE_SOLANA_DEVNET_RPC_URL` at build time, or add your own endpoint in Settings, which is stored only in your browser.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/spl404-forge&type=Date)](https://www.star-history.com/#nirholas/spl404-forge&Date)

<!-- three.ws:growth -->
## Support the project

If spl404-forge saves you time, **[star it on GitHub](https://github.com/nirholas/spl404-forge)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=spl404-forge%3A%20See%20what%20is%20really%20inside%20a%20Solana%20transaction%2C%20then%20inscribe%20your%20own%20files%20on-chain%20with%20your&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fspl404-forge) · [Share on Bluesky](https://bsky.app/intent/compose?text=spl404-forge%3A%20See%20what%20is%20really%20inside%20a%20Solana%20transaction%2C%20then%20inscribe%20your%20own%20files%20on-chain%20with%20your%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fspl404-forge) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fspl404-forge) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fspl404-forge&t=spl404-forge%3A%20See%20what%20is%20really%20inside%20a%20Solana%20transaction%2C%20then%20inscribe%20your%20own%20files%20on-chain%20with%20your) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fspl404-forge&title=spl404-forge%3A%20See%20what%20is%20really%20inside%20a%20Solana%20transaction%2C%20then%20inscribe%20your%20own%20files%20on-chain%20with%20your)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/spl404-forge` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/spl404-forge/issues) or [start a discussion](https://github.com/nirholas/spl404-forge/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/spl404-forge)](https://github.com/nirholas/spl404-forge/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
