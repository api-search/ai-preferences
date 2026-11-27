---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Collect, scrape, harvest, or store any data or personally identifiable information from the Services from other users of the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to get answers about the Vanilla Platform through an AI chatbot or other functionality
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.justvanilla.com
  train_ai:
    stance: conditional
    text: Vanilla does not use your personal data to train VAI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vanilla
provenance_date: '2026-11-10'
provider_name: Vanilla
provider_slug: vanilla
slug: vanilla-ai-preferences
source_date: '2026-11-10'
source_filename: vanilla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.justvanilla.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vanilla\naid: vanilla\nurl: https://www.justvanilla.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Vanilla does not use your personal data to train VAI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to get answers about the Vanilla Platform through an AI chatbot or other functionality\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Collect, scrape, harvest, or store any data or personally identifiable information from the Services from\n    other users of\
  \ the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.justvanilla.com\n"
source_yaml_url: https://artifacts.apis.io/vanilla/ai-preferences/vanilla-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Vanilla's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Estate Planning
- Wealth Management
- Financial Advisors
- Fintech
- Artificial Intelligence
- Software-as-a-Service
---
