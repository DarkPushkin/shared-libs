# shared-libs — Evolution Plan

**Project:** shared-libs (Shared Dart Packages)
**Current Cycle:** 16 (restructure complete)
**Next Cycle Target:** 17
**Status:** 3 packages pushed (models, api_client, widgets)

---

## Evolution Philosophy

> **Shared code is the nervous system. One change, three apps feel it.**

Every change here ripples to ParanoidX (via API), The-Isle, and Royal-Isle. Stability > velocity.

---

## Completed Cycles

| Cycle | Focus | Status |
|-------|-------|--------|
| 1-10 | Core models, basic API clients | ✅ |
| 11 | Chat models, SimpleX types | ✅ |
| 12 | Treasury, governance models | ✅ |
| 13 | Radio, ParanoidX models | ✅ |
| 14 | Widgets library v1 | ✅ |
| 15 | API client coverage (all 283 endpoints) | ✅ |
| 16 | **Restructure** — extracted to `/home/tomas/shared/` | ✅ |

---

## Current State (Cycle 16)

✅ **Models** (`models/`) — 25 model files, all domains covered
✅ **API Client** (`api_client/`) — 15 client modules, all endpoints
✅ **Widgets** (`widgets/`) — 12 reusable components

---

## Cycle 17: "API Sync & Type Safety"

**Goal:** Perfect parity with ParanoidX v px-node-C41-C60

| Task | Detail | Effort |
|------|--------|--------|
| 17.1 | Audit all 283 endpoints → models + client methods | 1 day |
| 17.2 | Add missing response models (new endpoints since b61) | 1 day |
| 17.3 | Strict null safety audit (no `dynamic`, no `Object?`) | 0.5 day |
| 17.4 | Generate `freezed`/`json_serializable` for all models | 1 day |
| 17.5 | Version bump to 1.0.0, publish to local pub cache | 0.5 day |

**Approval Gate:** `flutter pub get` in The-Isle & Royal-Isle → zero errors.

---

## Cycle 18: "Widget System v2"

| Task | Detail |
|------|--------|
| 18.1 | Theme-aware widgets (IslandTheme, RoyalTheme) |
| 18.2 | `IsleEmblem` with Lottie/Rive animation |
| 18.3 | `ChatMessageBubble` — markdown, code blocks, reply thread |
| 18.4 | `MetricsPanel` — real-time WebSocket data |
| 18.5 | Accessibility (semantics, contrast, font scaling) |

---

## Cycle 19: "Testing & CI"

| Task | Detail |
|------|--------|
| 19.1 | Unit tests for all models (serialization, equality) |
| 19.2 | API client contract tests (mock server) |
| 19.3 | Widget golden tests |
| 19.4 | GitHub Actions: test on push, publish on tag |
| 19.5 | Code coverage > 80% |

---

## Cycle 20: "Developer Experience"

| Task | Detail |
|------|--------|
| 20.1 | `melos` or `dart pub workspace` for monorepo management |
| 20.2 | Auto-generated API docs (dartdoc + GitHub Pages) |
| 20.3 | Breaking change detector (CI) |
| 20.4 | Example app showcasing all widgets |
| 20.5 | Migration guides for major versions |

---

## Cycle 21: "Platform Packages"

| Task | Detail |
|------|--------|
| 21.1 | `shared_secure_storage` — platform-specific secure storage |
| 21.2 | `shared_tor` — Tor SOCKS5 client wrapper |
| 21.3 | `shared_simplex` — SimpleX transport bindings |
| 21.4 | `shared_crypto` — BIP39, Ed25519, AES-GCM unified |

---

## Versioning Strategy

| Version | Meaning |
|---------|---------|
| `0.x.y` | Pre-1.0, breaking changes allowed |
| `1.0.0` | Stable API, ParanoidX v1.0 compatible |
| `1.x.y` | Backward-compatible additions |
| `2.0.0` | Breaking changes (ParanoidX v2.0) |

**Current:** `1.0.0-dev` (pre-release)

---

## Dependency Graph

```
ParanoidX (Go) ──REST──▶ api_client ──uses──▶ models
                            │
                            ▼
                      widgets ◀──uses── models
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
        The-Isle                      Royal-Isle
```

---

## Release Process

1. Update version in all 3 `pubspec.yaml`
2. `CHANGELOG.md` entry per package
3. Git tag: `shared-v1.0.0`
4. `dart pub publish --dry-run` (local verification)
5. Push tag → GitHub Actions publishes to pub.dev (optional) or local cache

---

## Resource Estimates

| Resource | Development | CI |
|----------|-------------|----|
| RAM | 2 GB | 1 GB |
| SSD | 500 MB | 200 MB |
| CPU | 2 cores | 2 cores |

---

*"The nervous system does not scream. It conducts."*

**Next Review:** Cycle 17 completion — Perfect API parity, zero build errors.