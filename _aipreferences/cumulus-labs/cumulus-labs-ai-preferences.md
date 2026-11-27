---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (l) Uses automated tools to scrape, mine, or extract data from the Service outside of the intended API usage.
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
    llms_txt_url: null
    x-probed: https://cumuluslabs.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cumulus Labs
provenance_date: '2026-11-09'
provider_name: Cumulus Labs
provider_slug: cumulus-labs
slug: cumulus-labs-ai-preferences
source_date: '2026-11-09'
source_filename: cumulus-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cumuluslabs.io/terms-of-service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cumulus Labs\naid: cumulus-labs\nurl: https://cumuluslabs.io/terms-of-service.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (l) Uses automated tools to scrape, mine, or extract data from the Service outside of the intended API usage.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://cumuluslabs.io\n"
source_yaml_url: https://artifacts.apis.io/cumulus-labs/ai-preferences/cumulus-labs-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cumulus Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Inference
- LLM
- AI Infrastructure
- GPU
- Machine Learning
- Model Serving
- Fine-Tuning
- API Gateway
- Y Combinator
---
