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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.easol.com
  train_ai:
    stance: prohibited
    text: use, or allow others to use, the Services or any data obtained through them to develop, train, or improve any machine-learning or artificial-intelligence system
  train_genai:
    stance: prohibited
    text: use, or allow others to use, the Services or any data obtained through them to develop, train, or improve any machine-learning or artificial-intelligence system (including large language models or generative AI tools).
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Easol
provenance_date: '2026-11-09'
provider_name: Easol
provider_slug: easol
slug: easol-ai-preferences
source_date: '2026-11-09'
source_filename: easol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://easol.com/creator-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Easol\naid: easol\nurl: https://easol.com/creator-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use, or allow others to use, the Services or any data obtained through them to develop, train, or improve\n    any machine-learning or artificial-intelligence system\ntrain_genai:\n  stance: prohibited\n  text: use, or allow others to use, the Services or any data obtained through them to develop, train, or improve\n    any machine-learning or artificial-intelligence system (including large language models or generative AI tools).\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.easol.com\n"
source_yaml_url: https://artifacts.apis.io/easol/ai-preferences/easol-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Easol's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Experience Commerce
- Ticketing
- Booking
- Payments
- Event
- Travel
- CRM
---
