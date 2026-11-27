---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including by using any robot, spider, scraper or other automated means to access the Services or extract data from them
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
    x-probed: https://www.planhat.com
  train_ai:
    stance: prohibited
    text: use any output of the feature to train, fine-tune or improve any machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Planhat
provenance_date: '2026-11-10'
provider_name: Planhat
provider_slug: planhat
slug: planhat-ai-preferences
source_date: '2026-11-10'
source_filename: planhat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.planhat.com/legal/acceptable-use-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Planhat\naid: planhat\nurl: https://www.planhat.com/legal/acceptable-use-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any output of the feature to train, fine-tune or improve any machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including by using any robot, spider, scraper or other automated means to access the Services or extract\n    data from them\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.planhat.com\n"
source_yaml_url: https://artifacts.apis.io/planhat/ai-preferences/planhat-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Planhat's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Customer Success
- Customer Platform
- CRM
- Customer Data
- Analytics
- Revenue
- MCP
---
