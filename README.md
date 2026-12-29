<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="airsafe_rust_software — Project Banner" />
</p>

# AIRSAFE v3 — Rust, PostgreSQL, Next.js & On-Chain Verification

## Detailed Summary

Tamper-evident indoor-air transmission-risk monitoring workspace (`airsafe3/`). Device readings from ESP32 nodes (or the Wokwi virtual node bridge) are authenticated with API keys and optional Ed25519 signatures, hashed into a Merkle ledger inside a Rust Axum backend backed by PostgreSQL, anchored to an EVM smart contract (`contracts/`), and exposed to a Next.js web interface with Sign-In with Ethereum (SIWE).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  ESP["ESP32 Firmware (firmware/)"] -->|"HTTP POST + API key / Ed25519"| AXUM["Rust Axum API (:8000)"]
  WOK["Wokwi Virtual Node"] -->|"Serial -> wokwi_bridge.mjs"| AXUM
  AXUM --> PG["PostgreSQL Database"]
  AXUM --> MERK["Merkle Ledger & EVM Anchor (contracts/)"]
  WEB["Next.js Web App (web/)"] <-->|"REST + SIWE Wallet"| AXUM
```

## Process Flow

```mermaid
flowchart TD
  A["1. ESP32 / Wokwi captures indoor air telemetry"] --> B["2. Payload signed (Ed25519) & posted to /api/ingest/reading"]
  B --> C["3. Rust Axum verifies key/signature & validates schema"]
  C --> D["4. Reading persisted in PostgreSQL & hashed into Merkle ledger"]
  D --> E["5. Server signs & anchors Merkle root on EVM smart contract"]
  E --> F["6. Browser / CLI independently re-verifies any reading"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend API** | Rust (Axum) |
| **Frontend** | Next.js, JavaScript / CSS |
| **Blockchain** | Solidity smart contracts (`contracts/`), EVM anchoring, SIWE |
| **Database** | PostgreSQL |
| **Firmware & Sim** | C / C++ ESP32 firmware, Wokwi serial bridge (`tools/wokwi_bridge.mjs`) |
| **DevOps** | Docker, Docker Compose, Shell / PowerShell scripts |

## Repository Structure

- `airsafe3/backend/` — Rust Axum API & Merkle verification
- `airsafe3/contracts/` — EVM smart contracts
- `airsafe3/firmware/` & `airsafe3/wokwi/` — ESP32 node & virtual simulation
- `airsafe3/web/` — Next.js dashboard
- `airsafe3/docs/`, `scripts/`, `tools/` — guides & utilities
- `analysis-panel.png` — reference UI snapshot

## Getting Started

See [`airsafe3/README.md`](airsafe3/README.md) and `airsafe3/docker-compose.yml` for full setup instructions.
