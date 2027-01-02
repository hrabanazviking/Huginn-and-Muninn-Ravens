# Strix memory resilience: Huginn-and-Muninn-Ravens

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README.md](https://github.com/hrabanazviking/Huginn-and-Muninn-Ravens/blob/6bd231dce9617841dba5d9a87f8813c44b040f4f/README.md) at `6bd231dce9617841dba5d9a87f8813c44b040f4f`.

Give decay/consolidation and local retrieval independent byte and page budgets. Preserve exact candidates with streamed top-K where feasible, measure per-connection SQLite page cache and bound concurrent connections, use indexed cursor continuation for long jobs. Assert local/Qdrant result/path parity where intended and verify crash-resume and bounded heap on oversized activation logs.
