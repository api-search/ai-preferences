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
    stance: allowed
    text: Analyzing documents and application materials using artificial intelligence;
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.verdantapp.com
  train_ai:
    stance: conditional
    text: including the tuning of local AI models, subject to strict confidentiality and privacy obligations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Verdant
provenance_date: '2026-11-10'
provider_name: Verdant
provider_slug: verdant
slug: verdant-ai-preferences
source_date: '2026-11-10'
source_filename: verdant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.verdantapp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Verdant\naid: verdant\nurl: https://www.verdantapp.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: including the tuning of local AI models, subject to strict confidentiality and privacy obligations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Analyzing documents and application materials using artificial intelligence;\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.verdantapp.com\n"
source_yaml_url: https://artifacts.apis.io/verdant/ai-preferences/verdant-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Verdant's own page on 2026-11-10.
synthetic: false
tags:
- Company
- GovTech
- Permitting
- Local Government
- Land Use Planning
- Artificial Intelligence
- Software-as-a-Service
---
