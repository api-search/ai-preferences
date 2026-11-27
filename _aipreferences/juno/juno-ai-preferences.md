---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engage in data scraping, data mining, or automated data collection without authorization.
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
    x-probed: https://juno.co
  train_ai:
    stance: prohibited
    text: Use the Services to develop or train competing AI models or datasets.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Juno
provenance_date: '2026-11-09'
provider_name: Juno
provider_slug: juno
slug: juno-ai-preferences
source_date: '2026-11-09'
source_filename: juno-ai-preferences.yml
source_heading: AI Preferences
source_page: https://juno.co/service-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Juno\naid: juno\nurl: https://juno.co/service-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services to develop or train competing AI models or datasets.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Engage in data scraping, data mining, or automated data collection without authorization.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://juno.co\n"
source_yaml_url: https://artifacts.apis.io/juno/ai-preferences/juno-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Juno's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Construction Management
- Real Estate
- Multifamily
- Prefabrication
- Modular Construction
- Mass Timber
- PropTech
- Owner's Representation
- Sustainability
- Professional Services
---
