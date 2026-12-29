# Design decisions

Each entry says what was chosen, why, and what would change the choice.

| Decision | Why | What would change it |
|---|---|---|
| One AI service, not a platform | One user group and one workflow can be finished and measured | A second workflow that agents ask for |
| Code calculates the money, not the AI | The same facts must give the same rupees every time | Nothing. This is fixed |
| RAG for the rules | A claim has to quote a real clause, and rules change | If one short rule covered every case |
| A person approves every claim | A wrong claim costs the travel agent trust and money | Nothing. This is fixed |
| Monolith | One developer, one thing to test and deploy | Separate teams, or one part needing far more servers |
| Postgres with pgvector | One database for cases and for rule search | Millions of rule chunks |
| OpenAI for LLM and embeddings | One key for both, and `tiktoken` is its own token counter | Test scores showing another model reads messages better |
