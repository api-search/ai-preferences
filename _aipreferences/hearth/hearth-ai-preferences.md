---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, access, monitor, index, frame, link, or copy any content or information on the Services by accessing the Services in an automated way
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
    x-probed: https://gethearth.com
  train_ai:
    stance: allowed
    text: Hearth may use AI Interaction Data to operate, maintain, improve, and develop the Services and HearthAI models, subject to the Hearth Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hearth
provenance_date: '2026-11-09'
provider_name: Hearth
provider_slug: hearth
slug: hearth-ai-preferences
source_date: '2026-11-09'
source_filename: hearth-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gethearth.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hearth\naid: hearth\nurl: https://gethearth.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Hearth may use AI Interaction Data to operate, maintain, improve, and develop the Services and HearthAI\n    models, subject to the Hearth Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, access, monitor, index, frame, link, or copy any content or information on the Services by accessing\n    the Services\
  \ in an automated way\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gethearth.com\n"
source_yaml_url: https://artifacts.apis.io/hearth/ai-preferences/hearth-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hearth's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Contractors
- Home Improvement
- Financing
- Payments
- Invoicing
- Scheduling
- Field Service Management
- AI Assistant
- Software-as-a-Service
---
