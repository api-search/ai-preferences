---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with the Service or the Site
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://bloomboard.com
  train_ai:
    stance: allowed
    text: This may also include using your User Content to train our Artificial Intelligence models to improve our products and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bloomboard
provenance_date: '2026-11-09'
provider_name: Bloomboard
provider_slug: bloomboard
slug: bloomboard-ai-preferences
source_date: '2026-11-09'
source_filename: bloomboard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bloomboard.com/terms/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bloomboard\naid: bloomboard\nurl: https://bloomboard.com/terms/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: This may also include using your User Content to train our Artificial Intelligence models to improve our\n    products and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts to collect information from or otherwise interact with the Service or the Site\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bloomboard.com\n"
source_yaml_url: https://artifacts.apis.io/bloomboard/ai-preferences/bloomboard-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bloomboard's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Talent Development
- K-12
- Higher Education
- Workforce
---
