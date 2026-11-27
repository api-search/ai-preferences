---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Services for any purpose, including monitoring or copying any of the material on the Services.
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
    x-probed: https://osmo.ai
  train_ai:
    stance: prohibited
    text: Use any content available on or via the Services (including any formulas, caption information, keywords, or other metadata) for any machine learning and/or artificial intelligence training or development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Osmo
provenance_date: '2026-11-10'
provider_name: Osmo
provider_slug: osmo-ai
slug: osmo-ai-ai-preferences
source_date: '2026-11-10'
source_filename: osmo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.osmo.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Osmo\naid: osmo-ai\nurl: https://www.osmo.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any content available on or via the Services (including any formulas, caption information, keywords,\n    or other metadata) for any machine learning and/or artificial intelligence training or development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access\
  \ the Services for any purpose,\n    including monitoring or copying any of the material on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://osmo.ai\n"
source_yaml_url: https://artifacts.apis.io/osmo-ai/ai-preferences/osmo-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Osmo's own page on 2026-11-10.
synthetic: false
tags:
- Fragrance
- Artificial Intelligence
- Product Development
- Manufacturing
- Packaging
---
