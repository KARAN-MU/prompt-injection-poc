# Prompt Injection Semantic Detector (POC)

This repository contains a minimal proof-of-concept for detecting prompt injection
in LLM inputs using semantic similarity.

## Approach
- Convert incoming prompts to embeddings
- Compare semantically against known malicious prompt intents
- Flag prompts exceeding a similarity threshold

## Notes
- Lightweight POC for feasibility validation
- Not production-ready
- Response actions are simulated
