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
    llms_txt_url: null
    x-probed: https://www.luel.ai
  train_ai:
    stance: conditional
    text: We do not use the materials you submit to the Service for processing, or the Output the Service returns to you, to train, fine-tune, or otherwise improve any artificial intelligence or machine learning model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Luel
provenance_date: '2026-11-09'
provider_name: Luel
provider_slug: luel
slug: luel-ai-preferences
source_date: '2026-11-09'
source_filename: luel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.luel.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Luel\naid: luel\nurl: https://www.luel.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We do not use the materials you submit to the Service for processing, or the Output the Service returns\n    to you, to train, fine-tune, or otherwise improve any artificial intelligence or machine learning model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.luel.ai\n"
source_yaml_url: https://artifacts.apis.io/luel/ai-preferences/luel-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Luel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Training Data
- Data Marketplace
- Multi-Modal
- Video
- Audio
- Data Licensing
---
