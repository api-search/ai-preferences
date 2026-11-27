---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Haus will execute an Action only after that Action has been approved by Customer through the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: any use of Customer Data by an AI Model in the provision of Services to Customer will comply with Applicable Laws
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cdn.prod.website-files.com/636c27cea6bf2a38e9eea317/6878fe6387ff9adcc55d2b96_llms.txt
    x-probed: https://www.haus.io
  train_ai:
    stance: conditional
    text: Anonymized and aggregated Customer Data may be used to support and improve the Services, including for the creation of benchmarks and training of AI Models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Haus
provenance_date: '2026-11-09'
provider_name: Haus
provider_slug: haus
slug: haus-ai-preferences
source_date: '2026-11-09'
source_filename: haus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.haus.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Haus\naid: haus\nurl: https://www.haus.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Anonymized and aggregated Customer Data may be used to support and improve the Services, including for the\n    creation of benchmarks and training of AI Models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: any use of Customer Data by an AI Model in the provision of Services to Customer will comply with Applicable\n    Laws\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Haus will execute an\
  \ Action only after that Action has been approved by Customer through the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/636c27cea6bf2a38e9eea317/6878fe6387ff9adcc55d2b96_llms.txt\n  x-probed: https://www.haus.io\n"
source_yaml_url: https://artifacts.apis.io/haus/ai-preferences/haus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Haus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketing
- Analytics
- Incrementality
- Measurements
- Attribution
- Media Mix Modeling
- Causal Inference
- Advertising
- MarTech
---
