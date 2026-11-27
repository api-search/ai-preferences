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
    stance: conditional
    text: Customer acknowledges that the DeepScribe Services and its capabilities rely on insights derived from Customer Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.deepscribe.ai
  train_ai:
    stance: conditional
    text: Customer grants DeepScribe a worldwide, royalty-free license to use, store, host, perform, display and create derivative works from the Customer Data, including by combining Customer Data with data from third party sources and utilizing machine learning and artificial intelligence applications
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeepScribe
provenance_date: '2026-11-09'
provider_name: DeepScribe
provider_slug: deepscribe
slug: deepscribe-ai-preferences
source_date: '2026-11-09'
source_filename: deepscribe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.deepscribe.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeepScribe\naid: deepscribe\nurl: https://www.deepscribe.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer grants DeepScribe a worldwide, royalty-free license to use, store, host, perform, display and create\n    derivative works from the Customer Data, including by combining Customer Data with data from third party sources\n    and utilizing machine learning and artificial intelligence applications\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer acknowledges that the DeepScribe Services and its capabilities rely on insights\
  \ derived from Customer\n    Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.deepscribe.ai\n"
source_yaml_url: https://artifacts.apis.io/deepscribe/ai-preferences/deepscribe-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from DeepScribe's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Clinical Documentation
- Medical Scribe
- Ambient AI
- Speech Recognition
- Medical Coding
- HIPAA
- EHR Integration
- Oncology
- Cardiology
- Value-Based Care
- Enterprise Saas
---
