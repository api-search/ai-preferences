---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.confident-ai.com/llms.txt
    x-probed: https://www.confident-ai.com
  train_ai:
    stance: prohibited
    text: Confident AI agrees that it will not use, process, or otherwise leverage Customer Data to train, improve, or develop any machine learning or artificial intelligence models without the Customer's prior explicit written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeepEval
provenance_date: '2026-11-09'
provider_name: DeepEval
provider_slug: deepeval
slug: deepeval-ai-preferences
source_date: '2026-11-09'
source_filename: deepeval-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.confident-ai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeepEval\naid: deepeval\nurl: https://www.confident-ai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Confident AI agrees that it will not use, process, or otherwise leverage Customer Data to train, improve,\n    or develop any machine learning or artificial intelligence models without the Customer's prior explicit written\n    consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.confident-ai.com/llms.txt\n  x-probed: https://www.confident-ai.com\n"
source_yaml_url: https://artifacts.apis.io/deepeval/ai-preferences/deepeval-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from DeepEval's own page on 2026-11-09.
synthetic: false
tags:
- LLM Evaluation
- LLM Testing
- Evaluation Framework
- Evaluation Metrics
- LLM Observability
- LLM as a Judge
- G-Eval
- RAG Evaluation
- Agent Evaluation
- Hallucination Detection
- Bias Detection
- Toxicity Detection
- Red Teaming
- Benchmarks
- MMLU
- Synthetic Data Generation
- Prompt Optimization
- CI/CD
- Pytest
- Python
- Open Source
- Apache 2.0
- MCP
---
