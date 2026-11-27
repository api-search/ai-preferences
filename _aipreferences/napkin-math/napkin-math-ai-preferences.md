---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: reverse engineer, scrape, probe, or automate access to the service without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: processing your inputs to provide AI-assisted features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://napkinmath.club
  train_ai:
    stance: prohibited
    text: use the service or its content to build competing products, datasets, or models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Napkin Math
provenance_date: '2026-11-10'
provider_name: Napkin Math
provider_slug: napkin-math
slug: napkin-math-ai-preferences
source_date: '2026-11-10'
source_filename: napkin-math-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.paperstar.cc/napkin-math/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Napkin Math\naid: napkin-math\nurl: https://www.paperstar.cc/napkin-math/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the service or its content to build competing products, datasets, or models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: processing your inputs to provide AI-assisted features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: reverse engineer, scrape, probe, or automate access to the service without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://napkinmath.club\n"
source_yaml_url: https://artifacts.apis.io/napkin-math/ai-preferences/napkin-math-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Napkin Math's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Nutrition
- Food Journal
- Health
- Diet
- Artificial Intelligence
- Consumer Applications
- Mobile App
- iOS
---
