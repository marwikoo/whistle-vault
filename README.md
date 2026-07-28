# WhistleVault

A capability-gated encrypted disclosure vault on [GenLayer](https://genlayer.com). Whistleblower disclosures are sealed on-chain; a sealed blob's cipher URI and decryption-key fragment are released only to a caller holding a valid, scope-bound capability token whose holder, ops, and expiry all match the request.

## How it works

1. Submit: a whistleblower seals an encrypted disclosure with a GEN bond. The contract HEAD-checks the cipher URI and an LLM judges whether the stated classification is plausible.
2. Grant a capability: the submitter mints a scope-bound capability token — a bitmask of permitted ops with a sequence-based expiry — for a chosen holder.
3. Reveal: a holder presents a capability. If holder, ops, expiry, and revocation all check out, the vault releases the cipher URI or derives the decryption-key fragment.
4. File a finding: a reviewer holding a `FILE_FINDING` capability submits a verdict draft; the contract fetches the evidence URI and an LLM judges the finding's coherence.
5. Adjudicate: all findings are synthesized into a final verdict by a custom reconciler, which gates bounty payout and bond slashing.

## Architecture

```
backend/whistle-vault.py   GenLayer Intelligent Contract (Python, runs on the GenVM)
frontend/                  React + Vite + TypeScript app (genlayer-js, RainbowKit, wagmi)
```

Authorization happens in exactly one helper — `_require_cap` — so every privileged call is gated by a single, auditable capability check rather than scattered address comparisons.

## Live deployment

- **Network**: GenLayer Studionet (chain id 61999)
- **App**: https://marwikoo.github.io/whistle-vault/
- **Direct vault workspace**: https://marwikoo.github.io/whistle-vault/#/vault
- **Contract explorer**: https://explorer-studio.genlayer.com/address/0x9C2120efBa5a36a47d3e1077816BeB3052Fce81E
- **Finalized deploy transaction**: https://explorer-studio.genlayer.com/tx/0x7289d1e9d5f3b18316e75be708b0aafa054298331edec69b8db14aecf15f2d77
- **GenLayer source**: [`backend/whistle-vault.py`](backend/whistle-vault.py)

The deployed source is byte-for-byte identical to the repository source:

```text
SHA-256  8be75e4ba98356b9212eb98687b3223a899e561bfe47af69eaace8fa99ed2d79
```

For a copy-paste-ready Projects & Milestones resubmission, see
[`SUBMISSION.md`](SUBMISSION.md).

## Run locally

```bash
cd frontend
npm install
npm run dev
npm run build
```

The committed `.env` holds the public Studionet config; no secrets are required. Copy `.env.example` to `.env.local` only to override.

## Environment variables

| Name | Required | Description |
|------|----------|-------------|
| `VITE_CONTRACT_ADDRESS` | yes | Deployed WhistleVault contract on Studionet |
| `VITE_CHAIN_ID` | yes | GenLayer chain id (61999) |
| `VITE_RPC_URL` | yes | Studionet JSON-RPC endpoint |

## Deploy the contract

```bash
npx genlayer deploy --contract backend/whistle-vault.py
```

## Verify the evidence

```bash
genvm-lint check backend/whistle-vault.py --json
genlayer network set studionet
genlayer schema 0x9C2120efBa5a36a47d3e1077816BeB3052Fce81E
genlayer receipt 0x7289d1e9d5f3b18316e75be708b0aafa054298331edec69b8db14aecf15f2d77
```

## Contract methods (`WhistleVault`)

| Method | Type | Description |
|--------|------|-------------|
| `submit_disclosure` | payable | Seal an encrypted disclosure with a bond; HEAD-checks the cipher URI and LLM-vets the classification. |
| `fund_bounty` | payable | Add GEN to a disclosure's bounty pool. |
| `post_subject_defense` | payable | The named subject posts a defense URI and bond. |
| `grant_cap` | write | Submitter mints a scope-bound capability (ops bitmask + TTL) for a holder. |
| `revoke_cap` | write | Submitter revokes a capability. |
| `reveal_cipher` | write | Present a `READ_CIPHER` cap to release the cipher URI. |
| `reveal_key` | write | Present a `READ_KEY` cap to derive the decryption-key fragment. |
| `file_finding` | write | Present a `FILE_FINDING` cap to file a finding; fetches evidence and LLM-judges coherence. |
| `adjudicate` | write | Synthesize all findings into a final verdict via the custom reconciler. |
| `pay_bounty` | write | Present a `PAY_BOUNTY` cap to release a share of the bounty pool. |
| `slash_for_false_accusation` | write | Present a `SLASH` cap to slash the bond on a disproved disclosure. |
| `grant_anonymity` | write | Submitter zeroes their own address on a disclosure. |
| `disclosure_meta` | view | Sealed metadata for a disclosure; requires a `READ_META` cap. |
| `cap` | view | Look up a capability's holder, ops, and expiry. |
| `caps_for` | view | Capability ids held by an address. |
| `bounty_pool` | view | Current bounty pool balance for a disclosure. |
| `disclosures_by_classification` | view | Disclosure ids in a classification bucket. |
| `finding` | view | Look up a filed finding by id. |

## License

MIT
