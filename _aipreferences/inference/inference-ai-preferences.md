---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Service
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
    llms_txt_url: https://inference.net/llms.txt
    x-probed: https://inference.net
  train_ai:
    stance: prohibited
    text: use any content available on or via the Service (including any caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Inference
provenance_date: '2026-11-09'
provider_name: Inference
provider_slug: inference
slug: inference-ai-preferences
source_date: '2026-11-09'
source_filename: inference-ai-preferences.yml
source_heading: AI Preferences
source_page: https://inference.net/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Inference\naid: inference\nurl: https://inference.net/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any content available on or via the Service (including any caption information, keywords, or other metadata)\n    for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any robot, spider, scraper, off-line reader, data\
  \ mining tool, data gathering or extraction tool, or\n    any other automated means to access the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://inference.net/llms.txt\n  x-probed: https://inference.net\n"
source_yaml_url: https://artifacts.apis.io/inference/ai-preferences/inference-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Inference's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Inference
- Observability
- Model Training
- Model Deployment
- MCP
---
