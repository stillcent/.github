<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/stillcent/.github/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/stillcent/.github/main/assets/banner-light.svg">
  <img alt="StillCent — On-device money tracking. No logging. No cloud. Every cent." src="https://raw.githubusercontent.com/stillcent/.github/main/assets/banner-light.svg" width="100%">
</picture>

<br/>

**StillCent** is a privacy-first, local-only financial tracker for **Android** and **iOS** that turns transactional bank, card, and UPI SMS alerts into an encrypted ledger, interactive Cash-Flow Heatmap, and Monthly Statement—with **zero cloud inference, zero analytics trackers, and zero financial data leaving the device**.

Instead of trusting raw LLM outputs, StillCent pairs **hardware-tuned on-device small language models** with a **deterministic host verification harness** shared across platforms via SHA-256-bound contracts.

---

## Repositories

| Repository | Role | Stack |
| :--- | :--- | :--- |
| [**`stillcent-intelligence`**](https://github.com/stillcent/stillcent-intelligence) | Canonical SMS pipeline contracts (`stillcent.sms-pipeline/1`), GBNF grammars, prompts, Python reference pipeline, evaluation harness, and native asset sync | Python 3.11, JSON Schema, GBNF, SQLCipher |
| [**`stillcent-android`**](https://github.com/stillcent/stillcent-android) | Native Android client with hardware-tuned `llama.cpp` JNI inference, encrypted Room/SQLCipher storage, and opt-in background SMS intake | Kotlin, Jetpack Compose, `llama.cpp` (Arm KleidiAI), SQLCipher |
| [**`stillcent-ios`**](https://github.com/stillcent/stillcent-ios) | Native iOS client using Apple Foundation Models (`@Generable`), Shortcuts automation intake, and protected SwiftData storage with zero third-party packages | Swift 6, SwiftUI, SwiftData, Apple Foundation Models |

---

## System Architecture

```mermaid
flowchart LR
    A["Incoming Bank / UPI SMS"] --> B["Immutable Admission<br/>Encrypted Store"]
    B --> C["Deterministic Prefilter<br/>sms-prefilter/1"]
    C -->|"OTP / promo / noise"| T1["Body-Free Tombstone<br/>(SMS body purged)"]
    C -->|"eligible"| D["Advisory Structural Analyzer<br/>sms-analysis/2"]
    D --> E["On-Device SLM Extractor<br/>Android: llama.cpp + GBNF<br/>iOS: Apple Foundation Models"]
    E --> F["Deterministic Host Validator<br/>Strict JSON · Unicode-Scalar Grounding<br/>Exact Int64 Minor Units"]
    F -->|"valid none"| T2["Body-Free Tombstone<br/>(SMS body purged)"]
    F -->|"posted + unique account<br/>+ 5-min dedup clear"| P["Encrypted Ledger<br/>Atomic Settlement"]
    F -->|"abstain / ambiguous<br/>duplicate / error"| R["Grounded Review Queue<br/>Tap-Word Correction"]
```

---

## Inference & Systems Engineering Highlights

- **Hardware-Tuned Local Inference (Android):** `llama.cpp` over JNI with **Arm KleidiAI** (`arm64-v8a`) acceleration, **dynamic KV cache precision** (`F16` on FP16-capable CPUs, `Q8_0` fallback), auto thread sizing, **SHA-256-keyed static prefix caching**, and **GBNF grammar-constrained decoding** for guaranteed schema-valid JSON.
- **Native Guided Generation (iOS):** `SystemLanguageModel.default` with an 18-field `@Generable` flat schema projecting deterministically into the same canonical `stillcent.sms-extractor/1` contract—zero external dependencies.
- **Zero-Trust Verification Harness:** Every model output is verified by deterministic host code—single JSON object enforcement (rejecting duplicate keys/floats), exact Unicode-scalar span grounding against the original SMS, `Int64` minor-unit currency normalization, account alias resolution, and a 5-minute duplicate window.
- **Cross-Platform Contract Parity:** All prompts, GBNF grammars, JSON schemas, profiles, and golden prefilter test vectors are pinned in `release-manifest.json` with SHA-256 hashes and synchronized into both Android and iOS via `sync_native_assets.py`.
- **Privacy by Architecture:** Non-transactional alerts are immediately purged into body-free tombstones (`rawBody = ""`). Android uses Room + **SQLCipher (AES-256)** with Keystore-wrapped fail-closed keys; iOS uses protected SwiftData excluded from cloud backups.

---

## Design Language

Both native apps implement the **Rams Counterbalance** design language—a Swiss-precision editorial interface inspired by Dieter Rams' industrial instruments: warm Paper Light (`#F4F1EA`) and machined Carbon Dark (`#121315`), `1px` structural hairlines, tabular monospace numerals, and color reserved strictly for financial signal (Signal Vermilion for outflows/review, Ledger Green for inflows/verified, Warm Amber for direction).
