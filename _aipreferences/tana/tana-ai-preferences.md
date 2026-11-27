---
api_specs:
- filename: tana-addtonodev2-api-openapi.yml
  format: yaml
  label: Tana AddToNodeV2 API
  slug: tana-addtonodev2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tana/openapi/tana-addtonodev2-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automatic device, process, software or queries that intercepts, “mines,” scrapes or otherwise accesses the Service to monitor, extract, copy or collect information or data from or through the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This includes transfer to AI models for processing and augmentation as necessary to provide the Service to you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://tana.inc/llms.txt
    x-probed: https://tana.inc
  train_ai:
    stance: conditional
    text: Tana does not use your User Content to train, improve, or develop AI or machine learning models, unless we notify you in advance and provide you with an opportunity to opt out.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tana
provenance_date: '2026-11-10'
provider_name: Tana
provider_slug: tana
slug: tana-ai-preferences
source_date: '2026-11-10'
source_filename: tana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tana.inc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tana\naid: tana\nurl: https://tana.inc/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Tana does not use your User Content to train, improve, or develop AI or machine learning models, unless\n    we notify you in advance and provide you with an opportunity to opt out.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This includes transfer to AI models for processing and augmentation as necessary to provide the Service\n    to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automatic\
  \ device, process, software or queries that intercepts, “mines,” scrapes or otherwise accesses\n    the Service to monitor, extract, copy or collect information or data from or through the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://tana.inc/llms.txt\n  x-probed: https://tana.inc\n"
source_yaml_url: https://artifacts.apis.io/tana/ai-preferences/tana-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tana's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Note Taking
- Knowledge Management
- Productivity
- Artificial Intelligence
- Meetings
- Agents
- Collaboration
- Outliner
---
