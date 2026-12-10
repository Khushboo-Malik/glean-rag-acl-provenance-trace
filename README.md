# Glean - Enterprise RAG Permission & Provenance Inspector (Concept)

An unofficial engineering concept built by **Khushboo Malik** for Glean.

> I was exploring how Glean grounds enterprise Work AI answers across Slack, Jira, Confluence, and Google Drive and thought about how engineers debug permission boundaries and stale index results. So I built a small query provenance inspector showing per-chunk ACL gates, sync freshness against SLA, and citation drift on sample data.

## What it demonstrates
- **ACL Enforcement Preview**: Toggle between Engineering Lead and New Contractor personas to see private docs gated cleanly before retrieval context assembly.
- **Sync Freshness & SLA Flags**: Flags stale connector chunks (e.g., Confluence page indexed 9h ago vs 2h SLA) directly next to each cited snippet.
- **Security Hygiene**: Uses masked sample connector tokens (`gln_idx_••••(sample_token_masked)`).

## Live Demo
https://khushboo-malik.github.io/glean-rag-acl-provenance-trace/
