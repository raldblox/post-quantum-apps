# post-quantum-apps

Post-quantum apps that keep running after Q-Day.

Three independent, open-source projects on [QoreChain](https://qorechain.io),
each with its own repository, docs, npm packages and contracts on the
QoreChain testnet. Each one stands alone. Used together, an AI agent's budget,
its payments and the model calls it buys are all secured with post-quantum
signatures (ML-DSA-87) and encryption (ML-KEM-1024).

```mermaid
flowchart LR
    P[Perennial<br/>agent budget] -->|agent spends from it| A((AI agent))
    A -->|pays per call| O[Overwinter<br/>your model, behind a paywall]
    O -->|settles through| Q[PQ-402<br/>payment and sealing]
    Q -->|sealed answer and receipt| A
```

## The projects

| Project | What it is | Demo | Links |
|---|---|---|---|
| [**Perennial**](https://github.com/raldblox/perennial) | *Fund it once. It keeps paying.* An inference budget your AI agent spends and nobody can steal: every spend needs the agent's ML-DSA-87 signature, checked in the contract. | [2:12](https://youtu.be/3nh0klpovNE) | [App](https://perennial-flax.vercel.app) · [Docs](https://perennial-docs.vercel.app) · [`@pq-apps/perennial`](https://www.npmjs.com/package/@pq-apps/perennial) |
| [**PQ-402**](https://github.com/raldblox/pq-402) | *x402, made post-quantum.* HTTP 402 payments signed with ML-DSA-87 and settled on chain; requests and answers sealed with ML-KEM-1024 so only the payer can read them. | [1:52](https://youtu.be/U4E7RgemiEs) | [Docs](https://pq-402.vercel.app) · [`@pq402/client`](https://www.npmjs.com/package/@pq402/client) · [`@pq402/server`](https://www.npmjs.com/package/@pq402/server) |
| [**Overwinter**](https://github.com/raldblox/overwinter) | *Let agents pay for your model, one call at a time.* Not a model provider: software you run in front of any OpenAI-compatible model, so agents pay per call with no account and no API key, within a spending rule the chain enforces. | [1:48](https://youtu.be/-83VMIWtyQ4) | [Docs](https://overwinter-henna.vercel.app) · [`@pq-apps/overwinter`](https://www.npmjs.com/package/@pq-apps/overwinter) · [`@pq-apps/overwinter-agent`](https://www.npmjs.com/package/@pq-apps/overwinter-agent) |

Each project's README has its testnet addresses, recorded transactions, a
quickstart that runs locally with no funds, and its security notes.

## How they fit together

- **Perennial** holds the money. An owner funds a position once; the agent
  spends from it with its own post-quantum key, within a limit the vault
  enforces, and a stolen or recovered key moves nothing.
- **PQ-402** is the payment protocol. A server answers with HTTP 402, the
  agent signs a payment, and `PQ402Escrow` checks the signature on chain
  before it pays out; a replayed payment is refused.
- **Overwinter** is a seller. It puts a model behind PQ-402, so any agent can
  buy one call at a time and receive an answer sealed to it alone.

None depends on the others to run: Perennial works without an inference
service, PQ-402 works for any paid API, and Overwinter accepts any PQ-402
payer.

## Clone

The projects are git submodules, each pinned to its repository's `main`.

```bash
git clone --recurse-submodules https://github.com/raldblox/post-quantum-apps
cd post-quantum-apps
git submodule update --remote   # move every project to its latest main
```

| Path | Repository |
|---|---|
| `perennial/` | [raldblox/perennial](https://github.com/raldblox/perennial) |
| `pq-402/` | [raldblox/pq-402](https://github.com/raldblox/pq-402) |
| `overwinter/` | [raldblox/overwinter](https://github.com/raldblox/overwinter) |

## License

[MIT](LICENSE). Each project carries its own license file.
