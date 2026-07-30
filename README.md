# shared-libs

**Shared Dart Packages for Saint Mary Liberty Island Flutter Applications**

> *"One codebase to rule them all, one codebase to bind them."*

---

## Overview

This repository contains the shared Dart packages used by both **The-Isle** (civilian app) and **Royal-Isle** (admin app). By centralizing models, API clients, and widgets, we ensure consistency, reduce duplication, and enable rapid feature development across both applications.

## Packages

| Package | Path | Description |
|---------|------|-------------|
| **models** | `models/` | Data models for all domains: Wallet, Chat, Market, Treasury, Governance, Identity, Radio, ParanoidX |
| **api_client** | `api_client/` | HTTP clients for all ParanoidX endpoints (283+ APIs) |
| **widgets** | `widgets/` | Reusable UI components: NgDisplay, PulseDot, RadioPlayer, IsleEmblem, ChatBubbles, etc. |

---

## Package: models

**Location:** `models/`

Core data models used across both apps.

### Key Models

```dart
// Wallet & Economy
Wallet, Balance, MintResult, RedeemResult, Banknote, DividendRecord
MarketListing, MarketOrder, Escrow, Auction

// Chat (SimpleX)
ChatMessage, ChatContact, ChatContactInfo, ContactAlias
MessagePin, MessageReaction, MessageForward

// Treasury & Governance
ReserveState, OraclePrice, DeflationState, Constitution, Proposal, Vote
DividendPool, IssuanceRecord

// Identity
Identity, SecureIdentityService, Mnemonic, SeedPhrase

// Radio
RadioSchedule, RadioContent, RadioStation

// ParanoidX
VpnConfig, VpnStatus, DockerService, RoutingRule
```

### Usage

```yaml
dependencies:
  models:
    path: ../shared/models
```

```dart
import 'package:models/models.dart';

final wallet = Wallet(...);
final msg = ChatMessage(...);
```

---

## Package: api_client

**Location:** `api_client/`

Generated and hand-crafted HTTP clients for every ParanoidX endpoint group.

### Client Modules

| Client | Endpoints | Description |
|--------|-----------|-------------|
| `WalletApi` | `/api/wallet/*` | Create, balance, send, mint, redeem, banknotes, dividends |
| `MarketApi` | `/api/market/*` | Listings, orders, escrow, auctions |
| `TreasuryApi` | `/api/treasury/*` | Reserve, oracle, deflation, auto-mint, dividends |
| `GovApi` | `/api/gov/*` | Constitution, proposals, voting, delegation |
| `ChatApi` | `/api/chat/*` | History, send, edit, delete, pin, react, broadcast, search |
| `RadioApi` | `/api/radio/*` | Schedule, content, AI generation |
| `ParanoidXApi` | `/api/paranoidx/*` | Status, config, build, test, VPN |
| `AdminApi` | `/api/admin/*` | Info, metrics, Docker, services, backup, config |

### Features

- **Tor-aware** — Automatic `.onion` resolution via SOCKS5
- **Retry logic** — Exponential backoff with jitter
- **Request signing** — Optional Ed25519 request authentication
- **Response parsing** — Typed models from `models` package
- **Error handling** — Structured `ApiException` with codes

### Usage

```yaml
dependencies:
  api_client:
    path: ../shared/api_client
```

```dart
import 'package:api_client/api_client.dart';

final walletApi = WalletApi(baseUrl: 'http://127.0.0.1:8080');
final balance = await walletApi.getBalance(walletId);
```

---

## Package: widgets

**Location:** `widgets/`

Reusable, themed UI components used across both apps.

### Widget Catalog

| Widget | Description |
|--------|-------------|
| `NgDisplay` | Format NG/TLR amounts with proper decimals, colors |
| `PulseDot` | Animated connection/status indicator |
| `RadioPlayer` | Audio player with schedule, metadata, background playback |
| `IsleEmblem` | Island coat of arms / emblem with animation |
| `ChatMessageBubble` | Message bubble with reactions, pin, reply, forward |
| `ChatContactList` | Contact list with search, unread badges, groups |
| `BottomNavBar` | Themed bottom navigation (5 tabs) |
| `TopBar` | App bar with status, actions, profile |
| `MetricsPanel` | Real-time system metrics display |
| `DebugPanel` | Collapsible debug overlay |
| `RelaySelectorDialog` | SimpleX relay picker |
| `NtDisplay` | NG/NT toggle display |

### Usage

```yaml
dependencies:
  widgets:
    path: ../shared/widgets
```

```dart
import 'package:widgets/widgets.dart';

NgDisplay(amount: 31103480000, style: NgDisplayStyle.compact);
PulseDot(color: Colors.green, size: 12);
RadioPlayer(station: RadioStation.islandRadio);
IsleEmblem(size: 64, animated: true);
```

---

## Installation in Apps

Add to `pubspec.yaml` of **The-Isle** and **Royal-Isle**:

```yaml
dependencies:
  models:
    path: ../../shared/models
  api_client:
    path: ../../shared/api_client
  widgets:
    path: ../../shared/widgets
```

Then run:
```bash
flutter pub get
```

---

## Development

### Adding a New Model

1. Add model class to `models/lib/src/<domain>.dart`
2. Export in `models/lib/models.dart`
3. Run `flutter pub get` in both apps
4. Use in `api_client` and `widgets` as needed

### Adding a New API Endpoint

1. Add method to appropriate client in `api_client/lib/src/`
2. Use models from `models` package
3. Export in `api_client/lib/api_client.dart`
4. Test against live ParanoidX server

### Adding a New Widget

1. Create widget in `widgets/lib/src/`
2. Export in `widgets/lib/widgets.dart`
3. Add demo/example in `widgets/example/` (optional)
4. Use in both apps

---

## Versioning

All three packages are versioned together. Current version: **1.0.0-dev**

Update `pubspec.yaml` version in all three packages simultaneously.

---

## Related Repositories

- **ParanoidX** — Go backend server (API provider)
- **The-Isle** — Civilian Flutter app (consumer)
- **Royal-Isle** — Admin Flutter app (consumer)
- **the-grimoire** — Evolution Protocol, docs, bootstrap

---

*Saint Mary Liberty Island — Shared Infrastructure Division*