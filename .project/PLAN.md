# Kova SDK — Master Plan

## What is Kova?

Kova is an Android SDK that acts as a post-response AI interceptor with a private on-device memory layer.

It sits between an Android app's AI calls and the cloud provider. After the cloud responds, a small on-device model rewrites the response using locally stored user memory — without any personal data ever leaving the device.

The developer integrates Kova in a few lines. Their AI features become personalized. Their users' data stays private.

---

## The Problem Kova Solves

Every Android app that makes AI calls has the same problem: the cloud model starts from zero every time. It doesn't know the user, doesn't remember past sessions, doesn't accumulate anything.

Current solutions:
- Stuff context into the prompt → expensive, hits token limits, sends personal data to cloud
- Cloud memory layers (Mem0, Zep) → require sending user data to third-party servers
- Build it yourself → complex, time-consuming, no standard pattern

Kova solves this with a single SDK that keeps all memory on-device, costs the developer nothing extra in tokens, and requires minimal integration effort.

---

## Architecture

### The Single-Pass Flow (v1)

```
User query
    ↓
OkHttp Interceptor (outgoing)
    → forwards prompt as-is, no modification, no extra tokens
    ↓
Cloud AI (Gemini / OpenAI / Anthropic / any provider)
    ↓
OkHttp Interceptor (incoming)
    → catches raw response
    ↓
Vector Store Query (ObjectBox)
    → pulls relevant memories semantically matched to this query
    ↓
On-Device Model (Gemma 3 1B via LiteRT)
    → rewrites response using retrieved memory
    ↓
Personalized response delivered to app UI
```

### Key Design Decisions

- **No pre-cloud prompt modification in v1.** Adding tokens to outgoing prompts increases cost for developers. Post-cloud rewrite achieves personalization with zero token overhead. Pre-cloud hinting is a v2 feature, opt-in, with developer-controlled token limits.
- **Provider-agnostic.** Kova wraps OkHttp calls. It doesn't care which AI provider is being used.
- **Personal data never leaves the device.** The cloud model receives only the raw user query. All personalization happens on-device after the response arrives.

---

## Memory Layer

### Storage Stack

| Layer | Purpose | Technology |
|-------|---------|------------|
| Structured facts store | Explicit user data (preferences, restrictions, goals) | RoomDB |
| Vector memory store | Semantic memory from interaction patterns | ObjectBox Vector Search |
| Decay mechanism | Keeps memory bounded, removes stale context | WorkManager background job |
| Summarization | Compresses old memories into compact profiles | On-device model (Gemma 3 1B) |

### How Memory Gets In

1. **Explicit** — Developer calls `Kova.context().set("key", "value")` at known points (onboarding, profile setup)
2. **Passive inference** — SDK observes interaction patterns over time and extracts facts locally
3. **App integrations** — Developer connects health/fitness APIs; data flows locally from those APIs into Kova's store, never to cloud

### Memory Lifecycle

- New interactions → embeddings generated locally → stored in ObjectBox
- WorkManager job runs periodically → scores memories by recency + access frequency
- Below threshold → passed to on-device model for summarization or dropped
- Result: bounded memory store that stays relevant over time

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Kotlin |
| Interceptor | OkHttp Interceptor |
| Structured store | RoomDB |
| Vector store | ObjectBox Vector Search |
| On-device model | Gemma 3 1B via LiteRT-LM |
| Background jobs | WorkManager |
| Async | Coroutines + Flow |
| DI | Hilt |

---

## Developer API (Target)

```kotlin
// Initialize
Kova.init(context) {
    onDeviceModel(ModelConfig.GEMMA_3_1B)
    memoryDecayDays(30)
}

// Register explicit context
Kova.context().set("dietary_restrictions", "lactose intolerant")
Kova.context().set("preferred_language", "English")

// Wrap existing OkHttp client
val client = OkHttpClient.Builder()
    .addInterceptor(Kova.interceptor())
    .build()

// That's it. All AI calls through this client are now personalized.
```

---

## Build Stages

### Stage 1 — Core Interceptor (Current)
- [ ] Project structure setup (SDK module + demo app module)
- [ ] OkHttp interceptor that hooks into outgoing/incoming calls
- [ ] Basic response capture and passthrough (no modification yet)
- [ ] Unit tests for interceptor

### Stage 2 — On-Device Model Integration
- [ ] LiteRT-LM setup with Gemma 3 1B
- [ ] Response rewriting pipeline (raw response → model → personalized response)
- [ ] Latency benchmarking on mid-range device
- [ ] Streaming support so rewrite feels responsive

### Stage 3 — Memory Layer
- [ ] RoomDB structured facts store + Kova.context() API
- [ ] ObjectBox vector store integration
- [ ] Embedding pipeline (query → embedding → similarity search)
- [ ] Memory retrieval and injection into rewrite prompt

### Stage 4 — Memory Lifecycle
- [ ] WorkManager decay job
- [ ] Scoring algorithm (recency + access frequency)
- [ ] Summarization pipeline for old memories
- [ ] Memory store size benchmarking

### Stage 5 — Developer Experience
- [ ] Clean public API surface finalization
- [ ] Pre-built UI component (privacy settings toggle for end users)
- [ ] Comprehensive documentation
- [ ] Demo app (fitness vertical)

### Stage 6 — Publishing
- [ ] Maven Central publishing setup
- [ ] Sample app on Play Store
- [ ] README and integration guide

---

## Backlog (Not in v1)

- Pre-cloud prompt hinting (opt-in, developer-controlled token limit)
- Privacy profiles (Standard vs Private mode)
- Cross-session identity resolution
- iOS / KMP support
- Analytics dashboard for developers

---

## Open Questions

- Latency of on-device rewrite on low-end devices — acceptable threshold TBD after Stage 2 benchmarking
- ObjectBox vector search accuracy at small memory set sizes — evaluate after Stage 3
- Whether passive inference needs a separate lightweight classifier or can piggyback on Gemma

---

## Current Status

**Stage 1 — Not started**

Repo initialized. Plan written. AG setup in progress.
