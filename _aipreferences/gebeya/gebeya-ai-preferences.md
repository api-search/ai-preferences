---
claim_count: 3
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
    stance: allowed
    text: The Platform uses artificial intelligence technologies to process your text and voice prompts and generate application features, designs, and code.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.gebeya.com
  train_ai:
    stance: conditional
    text: 'Platform Training and Improvement: Gebeya may use anonymized or aggregated interaction data to improve models and platform features.'
  train_genai:
    stance: conditional
    text: 'Platform Data: Technical data may be used to improve generative AI models and core features.'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gebeya
provenance_date: '2026-11-09'
provider_name: Gebeya
provider_slug: gebeya
slug: gebeya-ai-preferences
source_date: '2026-11-09'
source_filename: gebeya-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gebeya.com/terms-and-condtions-ethiopia/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gebeya\naid: gebeya\nurl: https://gebeya.com/terms-and-condtions-ethiopia/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Platform Training and Improvement: Gebeya may use anonymized or aggregated interaction data to improve\n    models and platform features.'\ntrain_genai:\n  stance: conditional\n  text: 'Platform Data: Technical data may be used to improve generative AI models and core features.'\nai_use:\n  stance: allowed\n  text: The Platform uses artificial intelligence technologies to process your text and voice prompts and generate\n    application features, designs, and code.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.gebeya.com\n"
source_yaml_url: https://artifacts.apis.io/gebeya/ai-preferences/gebeya-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Gebeya's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Talent
- Africa
- Software-as-a-Service
- Marketplace as a Service
- Artificial Intelligence
- Ethiopia
---
