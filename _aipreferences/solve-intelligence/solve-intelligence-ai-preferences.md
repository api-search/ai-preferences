---
claim_count: 2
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
    content_signals: false
    llms_txt_url: https://www.solveintelligence.com/llms.txt
    x-probed: https://www.solveintelligence.com
  train_ai:
    stance: prohibited
    text: Solve shall not use, and shall ensure Third-Party LLM Providers or Third-Party Services (as defined below) do not use, any Customer Data (as defined below) to train, validate, update, improve, or modify any technologies that utilize machine learning
  train_genai:
    stance: prohibited
    text: Solve shall not use, and shall ensure Third-Party LLM Providers or Third-Party Services (as defined below) do not use, any Customer Data (as defined below) to train, validate, update, improve, or modify any technologies that utilize machine learning, deep learning, statistical learning algorithms, LLMs, neural networks
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Solve Intelligence
provenance_date: '2026-11-10'
provider_name: Solve Intelligence
provider_slug: solve-intelligence
slug: solve-intelligence-ai-preferences
source_date: '2026-11-10'
source_filename: solve-intelligence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.solveintelligence.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Solve Intelligence\naid: solve-intelligence\nurl: https://www.solveintelligence.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Solve shall not use, and shall ensure Third-Party LLM Providers or Third-Party Services (as defined below)\n    do not use, any Customer Data (as defined below) to train, validate, update, improve, or modify any technologies\n    that utilize machine learning\ntrain_genai:\n  stance: prohibited\n  text: Solve shall not use, and shall ensure Third-Party LLM Providers or Third-Party Services (as defined below)\n    do not use, any Customer Data (as defined\
  \ below) to train, validate, update, improve, or modify any technologies\n    that utilize machine learning, deep learning, statistical learning algorithms, LLMs, neural networks\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.solveintelligence.com/llms.txt\n  x-probed: https://www.solveintelligence.com\n"
source_yaml_url: https://artifacts.apis.io/solve-intelligence/ai-preferences/solve-intelligence-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Solve Intelligence's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Legal
- Legal Tech
- Intellectual Property
- Patents
- Artificial Intelligence
- Document Generation
- Search
- MCP
- Agents
---
