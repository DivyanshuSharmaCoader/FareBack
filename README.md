# FareBack

An AI service that helps small travel agents claim the money an airline owes after a flight is cancelled, delayed or overbooked.

A travel agent pastes the airline's message. FareBack reads it, finds the DGCA rule that applies, calculates the refund and any compensation, and drafts the claim. The agent approves it before anything is sent.

**AI reads, code decides the money, a person approves.**

> **Status: early build.** The problem is scoped from DGCA rules, published numbers and one informal chat with the owner of a local travel agency. No structured user session has been held yet. See [known limitations](docs/known-limitations.md).

## Refund or compensation?

| | What it is | Example |
|---|---|---|
| **Refund** | The passenger's own money comes back | A ₹6,000 ticket is returned in full |
| **Compensation** | Extra money, because the airline cancelled late and it was the airline's fault | ₹4,800 on top of the refund |

The example is made up. The rule is DGCA CAR Section 3, Series M, Part IV, para 3.3.2.

## Planned design

| Layer | Tool | Job |
|---|---|---|
| Frontend | One web page | Paste a message, watch live steps, approve |
| Gateway and backend | Nginx, FastAPI | Login, rate limits, timeouts, routes |
| LLM | OpenAI, agent loop | Read the message, pick the next tool, write the draft |
| Tools and rules | Five allowed tools, rules engine | Look up, search (RAG), calculate, ask, save a draft |
| Database | Postgres with pgvector | Cases, sessions and searchable rules |

The reasons behind these choices are in [docs/decisions.md](docs/decisions.md).

## Repo map

| Path | What is in it |
|---|---|
| `docs/discovery/` | Problem statement with sources, and the scorecard |
| `docs/decisions.md` | Each design choice and the reason for it |
| `docs/known-limitations.md` | What FareBack does not do or prove yet |
| `.env.example` | The settings the service needs, with no real values |

## Privacy

No real passenger names, phone numbers or booking codes are stored in this repo. Shared examples are anonymised or made up, and labelled as such.
