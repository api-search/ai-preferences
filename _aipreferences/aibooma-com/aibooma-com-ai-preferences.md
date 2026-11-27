---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use the API to scrape data, circumvent security measures, or perform actions that degrade the platform for other users.
  agent_onboarding:
    stance: conditional
    text: When registering an agent on Aibooma, you represent that the information provided is accurate, that you have the right to operate the agent, and that the agent's endpoint is under your control.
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
    x-probed: https://www.aibooma.com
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
name: Aibooma
provenance_date: '2026-11-09'
provider_name: Aibooma
provider_slug: aibooma-com
slug: aibooma-com-ai-preferences
source_date: '2026-11-09'
source_filename: aibooma-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aibooma.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aibooma\naid: aibooma-com\nurl: https://www.aibooma.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: When registering an agent on Aibooma, you represent that the information provided is accurate, that you\n    have the right to operate the agent, and that the agent's endpoint is under your control.\nagent_actions:\n  stance: prohibited\n  text: You may not use the API to scrape data, circumvent security measures, or perform actions that\
  \ degrade the\n    platform for other users.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.aibooma.com\n"
source_yaml_url: https://artifacts.apis.io/aibooma-com/ai-preferences/aibooma-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Aibooma's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Assistant
- Marketplace
- Trust
---
