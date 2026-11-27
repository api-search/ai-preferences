---
api_specs:
- filename: system-api-openapi.json
  format: json
  label: System REST API API
  slug: system-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/system/openapi/_original/system-api-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: violating or using manual or automated software or other means to access, “scrape,” “crawl” or “spider” any pages contained in the Service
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
    x-probed: https://system.com
  train_ai:
    stance: conditional
    text: without the Company’s express prior written consent, access the Service (or any portion thereof) for the purposes of getting information to develop, model, or train any artificial intelligence/machine learning models, including large language models
  train_genai:
    stance: conditional
    text: without the Company’s express prior written consent, access the Service (or any portion thereof) for the purposes of getting information to develop, model, or train any artificial intelligence/machine learning models, including large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: System
provenance_date: '2026-11-10'
provider_name: System
provider_slug: system
slug: system-ai-preferences
source_date: '2026-11-10'
source_filename: system-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.system.com/system/legal/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: System\naid: system\nurl: https://docs.system.com/system/legal/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: without the Company’s express prior written consent, access the Service (or any portion thereof) for the\n    purposes of getting information to develop, model, or train any artificial intelligence/machine learning models,\n    including large language models\ntrain_genai:\n  stance: conditional\n  text: without the Company’s express prior written consent, access the Service (or any portion thereof) for the\n    purposes of getting information to develop, model,\
  \ or train any artificial intelligence/machine learning models,\n    including large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: violating or using manual or automated software or other means to access, “scrape,” “crawl” or “spider”\n    any pages contained in the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://system.com\n"
source_yaml_url: https://artifacts.apis.io/system/ai-preferences/system-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from System's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- Population Health
- Knowledge Graph
- API Platform
- Public Benefit Corporation
---
