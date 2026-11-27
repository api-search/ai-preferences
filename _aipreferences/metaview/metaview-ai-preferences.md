---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.metaview.ai/llms.txt
    x-probed: https://www.metaview.ai
  train_ai:
    stance: conditional
    text: for its business purposes, including for machine learning and training, industry analysis, benchmarking, and analytics. All Aggregated Data will be in an aggregated and/or deidentified form only and will not identify you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Metaview
provenance_date: '2026-11-10'
provider_name: Metaview
provider_slug: metaview
slug: metaview-ai-preferences
source_date: '2026-11-10'
source_filename: metaview-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.metaview.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Metaview\naid: metaview\nurl: https://www.metaview.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: for its business purposes, including for machine learning and training, industry analysis, benchmarking,\n    and analytics. All Aggregated Data will be in an aggregated and/or deidentified form only and will not identify\n    you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n\
  \  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.metaview.ai/llms.txt\n  x-probed: https://www.metaview.ai\n"
source_yaml_url: https://artifacts.apis.io/metaview/ai-preferences/metaview-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Metaview's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Recruiting
- Hiring
- Talent Acquisition
- AI Agents
- Interview Notes
- Human Resources
---
