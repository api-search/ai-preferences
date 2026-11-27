---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use manual or automated software, devices, scripts, redirects, robots, other means or processes to access
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services available to you may include features or tools which consist of or utilize artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://leantaas.com
  train_ai:
    stance: conditional
    text: you hereby grant us and any third-party vendors we utilize to provide the AI Services a license to use your AI Content to provide and improve the AI Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LeanTaaS
provenance_date: '2026-11-09'
provider_name: LeanTaaS
provider_slug: leantaas
slug: leantaas-ai-preferences
source_date: '2026-11-09'
source_filename: leantaas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://leantaas.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LeanTaaS\naid: leantaas\nurl: https://leantaas.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: you hereby grant us and any third-party vendors we utilize to provide the AI Services a license to use your\n    AI Content to provide and improve the AI Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services available to you may include features or tools which consist of or utilize artificial intelligence\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use\
  \ manual or automated software, devices, scripts, redirects, robots, other means or processes\n    to access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://leantaas.com\n"
source_yaml_url: https://artifacts.apis.io/leantaas/ai-preferences/leantaas-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from LeanTaaS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Systems
- Hospital Operations
- Capacity Management
- Artificial Intelligence
- Machine Learning
- Predictive Analytics
- Scheduling
- Software-as-a-Service
---
