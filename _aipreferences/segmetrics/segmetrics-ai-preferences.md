---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means (bot, scraper, etc.) to access the Services other than through documented APIs and in compliance with their rate limits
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
    llms_txt_url: https://segmetrics.io/llms.txt
    x-probed: https://segmetrics.io
  train_ai:
    stance: prohibited
    text: 'we will not: sell Customer Data; use Customer Data to train artificial intelligence or machine-learning models'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SegMetrics
provenance_date: '2026-11-10'
provider_name: SegMetrics
provider_slug: segmetrics
slug: segmetrics-ai-preferences
source_date: '2026-11-10'
source_filename: segmetrics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://segmetrics.io/terms-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SegMetrics\naid: segmetrics\nurl: https://segmetrics.io/terms-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'we will not: sell Customer Data; use Customer Data to train artificial intelligence or machine-learning\n    models'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means (bot, scraper, etc.) to access the Services other than through documented APIs and\n    in compliance with their rate limits\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://segmetrics.io/llms.txt\n  x-probed: https://segmetrics.io\n"
source_yaml_url: https://artifacts.apis.io/segmetrics/ai-preferences/segmetrics-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from SegMetrics's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Analytics
- Attribution
- Marketing Analytics
- Reporting
- Business Intelligence
- Advertising
- Software-as-a-Service
- MCP
---
