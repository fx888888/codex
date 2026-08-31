# Core Meme Launchpad Blueprint

This repository contains a deployment blueprint for building a Core Chain meme-token launchpad inspired by Four.Meme-style ecosystems: no-code token creation, fair-launch bonding-curve trading, automated liquidity migration, project discovery, and operational guardrails.

> Note: this is an implementation plan and product/technical specification, not production smart-contract code. All contracts should be independently audited before mainnet deployment.

## Target chain

- **Network:** Core Chain EVM
- **Base asset:** CORE
- **Wallets:** MetaMask, OKX Wallet, Bitget Wallet, WalletConnect-compatible wallets
- **DEX migration target:** a Core-native Uniswap V2/V3-style DEX selected during implementation
- **Token standard:** ERC-20 compatible meme tokens

## Four.Meme-style feature set

The desired ecosystem should include the following launchpad primitives:

1. **No-code creation**: creators enter token name, symbol, description, logo, social links, and optional tags.
2. **Fair launch**: no presale, no hidden team allocation, and token supply controlled by launchpad contracts.
3. **Bonding-curve market**: users buy and sell against a deterministic curve before DEX graduation.
4. **Graduation / liquidity handoff**: when a token reaches the launch threshold, remaining token inventory and collected CORE are paired into DEX liquidity.
5. **Creator and platform fees**: fees are explicit, capped, and emitted in events for transparency.
6. **Discovery layer**: trending, newest, graduated, volume, market-cap, and tag-based feeds.
7. **Risk controls**: token metadata validation, malicious-link screening, holder concentration analytics, and visible warnings.
8. **Community growth tools**: comments, creator updates, profile pages, watchlists, referral links, and campaign pages.

## Reference architecture

```text
Frontend dApp
  ├─ Wallet connection
  ├─ Token launcher form
  ├─ Bonding-curve trading UI
  ├─ Discovery feeds
  └─ Admin / moderation console

Backend API
  ├─ Metadata service
  ├─ Image upload + moderation
  ├─ Indexer API
  ├─ Risk scoring service
  └─ Notification / webhook service

Indexer
  ├─ Factory events
  ├─ Curve buy/sell events
  ├─ Graduation events
  ├─ DEX liquidity events
  └─ Holder snapshots

Smart contracts on Core
  ├─ LaunchpadFactory
  ├─ MemeToken implementation / clone
  ├─ BondingCurve
  ├─ FeeVault
  ├─ LiquidityMigrator
  └─ EmergencyPause / AccessControl

Storage
  ├─ Postgres for indexed state
  ├─ Redis for hot feeds
  ├─ Object storage for images
  └─ IPFS/Arweave for immutable metadata
```

## Smart-contract modules

### LaunchpadFactory

Responsibilities:

- Deploy new meme token clones.
- Register immutable launch parameters.
- Create and initialize a bonding-curve pool.
- Enforce launch fee payment in CORE.
- Emit canonical events for indexers.

Suggested events:

- `TokenCreated(token, creator, name, symbol, metadataURI, curve)`
- `LaunchFeeUpdated(oldFee, newFee)`
- `TreasuryUpdated(oldTreasury, newTreasury)`

### MemeToken

Responsibilities:

- ERC-20 compatible token behavior.
- Mint full supply to launchpad-controlled curve/migrator contracts.
- Disable arbitrary creator minting.
- Optional EIP-2612 permit support.

Recommended constraints:

- Fixed supply at initialization.
- Immutable token metadata after launch, or updates gated through transparent governance.
- No blacklist, tax, or transfer-hook mechanics in fair-launch tokens.

### BondingCurve

Responsibilities:

- Quote buy and sell prices.
- Accept CORE for token purchases.
- Return CORE for token sales before graduation.
- Track cumulative raised CORE and sold token inventory.
- Trigger graduation once the threshold is met.

Recommended parameters:

- `totalSupply`: 1,000,000,000 tokens
- `curveAllocation`: 800,000,000 tokens
- `liquidityAllocation`: 200,000,000 tokens
- `graduationThreshold`: configurable CORE target
- `platformFeeBps`: 100 bps or lower at launch
- `creatorFeeBps`: optional and capped

### LiquidityMigrator

Responsibilities:

- Finalize the curve.
- Create or add liquidity to the selected Core DEX pair/pool.
- Burn or lock LP tokens according to product policy.
- Emit migration details for UI verification.

Policy recommendation:

- Lock LP tokens by default for a public minimum duration.
- Show LP lock address, unlock time, and DEX pair address on each token page.

### FeeVault

Responsibilities:

- Collect platform fees.
- Split creator rewards if enabled.
- Support multisig-controlled withdrawals.
- Emit accounting events.

## Backend services

### Metadata service

- Validates token name, symbol, logo, links, and description.
- Stores immutable JSON metadata on IPFS/Arweave after screening.
- Maintains mutable off-chain profile fields separately when needed.

### Indexer

- Consumes Core RPC/WebSocket logs.
- Normalizes launchpad and DEX events.
- Computes price, market cap, volume, liquidity, holder count, and graduation status.
- Publishes hot token lists into Redis.

### Risk engine

Initial checks:

- Duplicate token symbol/name warnings.
- Suspicious URL/domain detection.
- Creator wallet history.
- Sniper/bundle detection around early buys.
- Holder concentration and top-holder deltas.
- Liquidity lock status after graduation.

## Frontend pages

- `/` trending launches and search.
- `/create` no-code launch flow.
- `/token/:address` chart, buy/sell panel, comments, holders, and risk indicators.
- `/graduated` DEX-migrated tokens.
- `/profile/:address` creator and trader profiles.
- `/admin` moderation and operational controls.

## Deployment phases

### Phase 0: Discovery and parameter design

- Select Core RPC provider and DEX partner.
- Confirm launch fee, graduation threshold, fee splits, and LP lock policy.
- Produce tokenomics simulations for curve parameters.

### Phase 1: MVP testnet

- Implement factory, token clone, bonding curve, fee vault, and migration adapter.
- Build create page, token detail page, and buy/sell flow.
- Run indexer against Core testnet.
- Add end-to-end tests for token creation, trading, sellback, and graduation.

### Phase 2: Security hardening

- Unit and fuzz tests for curve accounting.
- Invariant tests for solvency and graduation states.
- External audit.
- Bug bounty scope.
- Multisig setup for admin roles.

### Phase 3: Mainnet beta

- Deploy contracts from multisig-controlled deployer.
- Launch with conservative fee caps and pause limits.
- Enable curated first campaigns and monitoring alerts.
- Publish contract addresses, audit reports, and admin-role documentation.

### Phase 4: Ecosystem expansion

- Add campaigns, referrals, community quests, AI-assisted token pages, and partner integrations.
- Introduce API endpoints for bots and analytics partners.
- Support optional launch templates while preserving fair-launch guarantees.

## Operational checklist

- [ ] Core testnet and mainnet RPC endpoints configured.
- [ ] DEX router/factory addresses verified.
- [ ] Multisig treasury created.
- [ ] Contract roles documented.
- [ ] Emergency pause runbook approved.
- [ ] Indexer reorg handling tested.
- [ ] Metadata moderation workflow tested.
- [ ] Audit completed and findings remediated.
- [ ] Public launch docs and risk disclosures published.

## Compliance and user-safety notes

A meme launchpad can expose users to high volatility, scams, and market manipulation. The product should avoid promising returns, should display strong risk warnings, and should retain counsel for jurisdiction-specific requirements before public launch.
