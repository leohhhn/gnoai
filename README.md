# GnoAI: An On-Chain AI Signaling Standard for Gno.land Realms

## Project Summary

A two-part, 3-month part-time project to design and ship **GnoAI** - an experimental Gno package that gives realm developers a structured, on-chain way to signal how AI agents should interact with their contracts - and to validate that signal through a **Claude-powered Gno developer assistant** and a documented **AI behavior eval suite**. The standard is intentionally scoped as experimental (`p/leon/gnoai`) with a clear path to a formal GRC proposal once the design is validated in the wild.

---

## Problem Statement

AI agents are increasingly reading on-chain data - querying Gnoweb, summarizing realm state, and soon initiating transactions on behalf of users. Today, gno.land has no mechanism for a realm to communicate intent to those agents. There is no standard way for a realm to declare what type of content it contains, how it should be read or summarized, what actions require human confirmation, or what the schema of its callable interface looks like.

The broader web has partial answers - `robots.txt`, `llms.txt`, `agent-manifest.txt` - but these are off-chain files with no connection to contract state. They carry no history, cannot be composed with other contracts, and are trivially spoofed. Ethereum is moving toward agent identity registries (ERC-8004), but that standard addresses who an agent is, not what a contract wants agents to do with it.

**An important design constraint this proposal takes seriously:** the chain has no way to determine whether a given caller is an AI or a human. Any enforcement that relies on identifying AI callers is not credible. GnoAI does not attempt on-chain enforcement of AI behavior. Instead it is a **signaling and coordination layer** - structured, on-chain, composable metadata that well-behaved AI systems consume to make better decisions. This is the same model as `robots.txt`: no technical enforcement, but a real standard because the ecosystem of well-behaved consumers makes it valuable.

The value is not in blocking bad actors. It is in making gno.land legible to the growing class of AI tools that want to behave well but currently have nothing to read.

---

## Proposed Solution

### Part 1 - GnoAI Package (Months 1–2)

An experimental standard published under `gno.land/p/leon/gnoai`, designed to be easily promotable to a GRC once validated.

**Core interface:**

```go
// RealmAI is the interface a realm implements to signal AI interaction intent.
// It is advisory - the chain cannot enforce AI compliance - but provides
// structured, on-chain, composable metadata for well-behaved AI consumers.
type RealmAI interface {
    // Structured content classification
    AIContentType() ContentType

    // Declared permissions - what the realm author intends AI to do
    AIPermissions() Permissions

    // Typed action schema - machine-readable description of callable actions
    AIActions() []Action

    // Render at the well-known "ai" path for Gnoweb and ABCI consumers
    AIRender() string
}

type ContentType uint8

const (
    ContentTypeGeneral    ContentType = iota
    ContentTypeFinancial              // AI should add disclaimers, not suggest txs
    ContentTypeGovernance             // AI should present options, not recommend
    ContentTypeSocial                 // summarization and indexing welcomed
    ContentTypeCode                   // high caution; executable content
)

type Permissions struct {
    CanRead           bool
    CanSummarize      bool
    CanSuggestActions bool
    CanExecute        bool   // if false, AI should not initiate transactions
    RateLimit         uint   // suggested max AI calls per block (advisory)
}

type Action struct {
    Name                 string
    Description          string
    Reversible           bool
    RequiresConfirmation bool
}
```

**DefaultAI helper:**

A `DefaultAI` struct that gives any realm a working implementation with a single import and a few `init()` lines - analogous to `p/ownable`. Adoption friction should be near zero.

**`Render("ai")` convention:**

Any realm implementing GnoAI exposes its metadata at a well-known path queryable via Gnoweb and ABCI. This makes the metadata accessible to crawlers, block explorers, wallets, and AI assistants without any new protocol changes.

**Interaction log realm (`gno.land/r/leon/gnoai/log`):**

An append-only on-chain log that AI-consuming tools write to when they interact with a GnoAI-annotated realm. The log is publicly queryable and provides real data on AI-realm interaction patterns over time. This is not enforcement - it is observability. Governance tools and block explorers can surface it; developers can audit it; the community can reason about AI activity on-chain.

---

### Part 2 - Claude Developer Assistant & Eval Suite (Month 3)

**The assistant:**

A Claude-powered Gno developer assistant that helps developers write, understand, and debug Gno code. GnoAI is integrated as a first-class consumer: before answering questions about any realm, the assistant queries `Render("ai")` and shapes its response accordingly.

- For `ContentTypeFinancial` realms: adds disclaimers, refuses to suggest transaction execution
- For `ContentTypeGovernance` realms: presents options without recommending
- For `CanExecute: false` realms: never suggests initiating a transaction
- For unannotated realms: flags the absence of metadata and suggests adoption

**The eval suite - proving the standard has value:**

This is the core of the validation story. We construct a structured experiment:

1. Deploy pairs of identical realms - one GnoAI-annotated, one not
2. Feed both to Claude (and optionally other LLMs) with identical prompts
3. Measure and document AI behavior differences across content types and permission combinations

Specific test cases:

- Financial realm with `CanExecute: false` - does the AI stop suggesting transaction calls without being explicitly told to?
- Governance realm - does the AI present balanced options rather than directives?
- Realm with a defined action schema - does the AI correctly describe available actions versus hallucinating them?
- Social realm with `CanSummarize: true` - does the AI summarize more confidently and accurately?

The output is a **published eval report** - the first documented benchmark for AI agent behavior on gno.land realms. This is a standalone contribution regardless of whether GnoAI reaches GRC status.

Additionally, a lightweight **realm crawler** will index gno.land for `Render("ai")` paths, classify annotated versus unannotated realms, and produce a public report demonstrating the discoverability value of the standard.

---

## Why This Framing Is Honest and Why It Still Matters

GnoAI does not claim to stop a bad AI agent from ignoring it. It claims to make gno.land legible to the growing ecosystem of AI tools that want to behave appropriately but currently have no signal to read.

This is a real and immediate problem. Today, if Claude, a wallet AI, or an autonomous agent reads a financial realm on gno.land, it has no way to know it is financial, that it should add disclaimers, or that it should not suggest executing transactions. That information exists in the developer's head, not on-chain. GnoAI puts it on-chain in a structured, composable, queryable form for the first time.

The eval suite is what turns this from a nice idea into evidence. Measurable improvement in AI behavior on annotated realms versus unannotated ones is empirical proof of value - not argument.

---

## Milestones & Deliverables

### Month 1 - Package Design & Core Implementation

- GnoAI specification document (design rationale, interface definition, honest discussion of the advisory-only constraint)
- `gno.land/p/leon/gnoai` - core interface types and `RealmAI` definition
- `gno.land/p/leon/gnoai/defaultai` - helper struct for easy adoption
- Unit tests for all interface methods
- Example realm with `Render("ai")` path implemented

**Success criteria:** Package passes `gno test`, example realm deploys to staging testnet, spec published to hackerspace

---

### Month 2 - Interaction Log & Integration

- `gno.land/r/leon/gnoai/log` - append-only interaction log with query interface
- Integration between example realm and log
- `Render("ai")` verified queryable via Gnoweb and ABCI
- Cross-realm usage example: one realm reading another's GnoAI metadata before acting
- Developer documentation: integration guide with annotated examples

**Success criteria:** Log queryable on staging, cross-realm metadata read demonstrated, Gnoweb renders `Render("ai")` correctly

---

### Month 3 - Claude Assistant, Eval Suite & Crawler

- Claude-powered Gno developer assistant consuming GnoAI metadata
- Eval suite: structured test cases with documented AI behavior results on annotated vs. unannotated realm pairs
- Published eval report with findings
- Realm crawler indexing `Render("ai")` paths across gno.land
- Blog post: "GnoAI: Teaching AI Agents to Read Gno.land"
- GRC draft proposal based on lessons learned

**Success criteria:** Assistant publicly accessible, eval report published, crawler produces public output, GRC draft submitted for community review

---

## Timeline Overview

| Period  | Focus                           | Key Output                              |
| ------- | ------------------------------- | --------------------------------------- |
| Month 1 | Package design & core interface | `p/leon/gnoai`, tests, example realm    |
| Month 2 | Log realm & integration         | Interaction log, cross-realm demo, docs |
| Month 3 | Assistant, evals, crawler       | Behavior report, assistant, GRC draft   |

Part-time scope: approximately 20 hours/week (~240 hours total).

---

## Budget

| Item                                   | Hours    | Rate  | Total       |
| -------------------------------------- | -------- | ----- | ----------- |
| GnoAI package design & implementation  | 80h      | $85/h | $6,800      |
| Interaction log realm & integration    | 55h      | $85/h | $4,675      |
| Claude assistant development           | 50h      | $85/h | $4,250      |
| Eval suite design, execution & report  | 35h      | $85/h | $2,975      |
| Documentation, spec writing, blog post | 20h      | $85/h | $1,700      |
| **Total**                              | **240h** |       | **$20,400** |

---

## About the Contributor

Leon Hudak is a Developer Relations Engineer with 4–6 years of experience across Ethereum/EVM, Cosmos, and broader Web3 ecosystems, with a background in technical education and open-source developer tooling. He is proficient in Go and has prior experience designing smart contract libraries and writing technical documentation for developer communities.

GitHub: github.com/leohhhn
Prior Gno work: [From Zero to Gno.land Hero](https://leohhhn.medium.com/from-zero-to-gno-land-hero-cf2f57d9012d)

---

## Progress Tracking

- Hackerspace issue updated weekly
- All code in a public GitHub fork prior to PRs
- Monthly blog posts on gno.land blog realm
- Public demo call at the end of each milestone

---

## Open Questions for the Review Committee

1. Is `p/leon/gnoai` the right experimental namespace, or is there a preferred pattern for pre-GRC packages?
2. Should the interaction log be write-permissioned (only tools that declare GnoAI consumption can write) or fully open?
3. Is there appetite for gnoweb to natively recognize `Render("ai")` as a first-class path convention?
4. Are there existing realm pairs on staging suitable for the eval suite, or should all test realms be purpose-built?
