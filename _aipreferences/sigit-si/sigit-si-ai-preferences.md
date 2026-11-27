---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or automate against the Service outside the supported Git and API endpoints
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
    llms_txt_url: null
    x-probed: https://sigit.si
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
name: sigit-si
provenance_date: '2026-11-10'
provider_name: sigit-si
provider_slug: sigit-si
slug: sigit-si-ai-preferences
source_date: '2026-11-10'
source_filename: sigit-si-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sigit.si/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: sigit-si\naid: sigit-si\nurl: https://sigit.si/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape or automate against the Service outside the supported Git and API endpoints\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sigit.si\n"
source_yaml_url: https://artifacts.apis.io/sigit-si/ai-preferences/sigit-si-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from sigit-si's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Git Hosting
- Artificial Intelligence
- Version Control
- Model Storage
- Open Source
---
