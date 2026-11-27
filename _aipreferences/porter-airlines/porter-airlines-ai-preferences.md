---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: accessing flyporter.com by the use of any automated or electronic devices commonly known in the Internet industry as robots or spiders, or by the use of other electronic search devices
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
    x-probed: https://www.flyporter.com
  train_ai:
    stance: prohibited
    text: use for training computing models, displaying, distributing, disclosing, or otherwise processing Porter Data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Porter Airlines
provenance_date: '2026-11-10'
provider_name: Porter Airlines
provider_slug: porter-airlines
slug: porter-airlines-ai-preferences
source_date: '2026-11-10'
source_filename: porter-airlines-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.flyporter.com/Content/Documents/TravelAgents/en/terms-and-conditions.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Porter Airlines\naid: porter-airlines\nurl: https://www.flyporter.com/Content/Documents/TravelAgents/en/terms-and-conditions.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use for training computing models, displaying, distributing, disclosing, or otherwise processing Porter\n    Data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: accessing flyporter.com by the use of any automated or electronic devices commonly known in the Internet\n   \
  \ industry as robots or spiders, or by the use of other electronic search devices\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.flyporter.com\n"
source_yaml_url: https://artifacts.apis.io/porter-airlines/ai-preferences/porter-airlines-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Porter Airlines's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Canada
- Aviation
- Airlines
- Flights
- Distribution
- GDS
- Booking
- Travel Agents
- Loyalty
---
