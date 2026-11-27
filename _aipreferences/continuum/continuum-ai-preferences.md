---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using scraping, crawling, bots, or automated tools to access the Site or services without our prior written permission.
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
    x-probed: https://gocontinuum.ai
  train_ai:
    stance: conditional
    text: you grant us a limited, non-exclusive right to process, store, transmit, and display your Customer Data solely for those purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Continuum
provenance_date: '2026-11-09'
provider_name: Continuum
provider_slug: continuum
slug: continuum-ai-preferences
source_date: '2026-11-09'
source_filename: continuum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gocontinuum.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Continuum\naid: continuum\nurl: https://gocontinuum.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: you grant us a limited, non-exclusive right to process, store, transmit, and display your Customer Data\n    solely for those purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Using scraping, crawling, bots, or automated tools to access the Site or services without our prior written\n    permission.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gocontinuum.ai\n"
source_yaml_url: https://artifacts.apis.io/continuum/ai-preferences/continuum-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Continuum's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Returns
- Warranty
- Reverse Logistics
- Supply Chain
- Post-Sales
- Distribution
- Manufacturing
- ERP Integration
- Artificial Intelligence
---
