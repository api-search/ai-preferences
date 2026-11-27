---
claim_count: 1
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
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.rezonant.app
  train_ai:
    stance: prohibited
    text: it shall not use such information for the purposes of training AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rezonant
provenance_date: '2026-11-10'
provider_name: Rezonant
provider_slug: rezonant
slug: rezonant-ai-preferences
source_date: '2026-11-10'
source_filename: rezonant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rezonant.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rezonant\naid: rezonant\nurl: https://rezonant.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: it shall not use such information for the purposes of training AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rezonant.app\n"
source_yaml_url: https://artifacts.apis.io/rezonant/ai-preferences/rezonant-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Rezonant's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Product Management
- Software Development
- AI Agents
- Developer Tools
- Engineering
- Project Management
---
