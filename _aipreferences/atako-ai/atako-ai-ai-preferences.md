---
api_specs:
- filename: atako-ai-api-openapi.json
  format: json
  label: Atako API API
  slug: atako-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atako-ai/openapi/_original/atako-ai-api-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: make automated, mass or abusive use of the Platform (scraping, requests intended to exhaust quotas, reverse engineering through the accumulation of responses)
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
    llms_txt_url: https://atako.ai/llms.txt
    x-probed: https://atako.ai
  train_ai:
    stance: prohibited
    text: It does not sell Customer Data and does not use it to train models.
  train_genai:
    stance: prohibited
    text: Atako does not produce content and does not train any model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atako
provenance_date: '2026-11-09'
provider_name: Atako
provider_slug: atako-ai
slug: atako-ai-ai-preferences
source_date: '2026-11-09'
source_filename: atako-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atako.ai/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atako\naid: atako-ai\nurl: https://atako.ai/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: It does not sell Customer Data and does not use it to train models.\ntrain_genai:\n  stance: prohibited\n  text: Atako does not produce content and does not train any model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: make automated, mass or abusive use of the Platform (scraping, requests intended to exhaust quotas, reverse\n    engineering through the accumulation of responses)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atako.ai/llms.txt\n  x-probed: https://atako.ai\n"
source_yaml_url: https://artifacts.apis.io/atako-ai/ai-preferences/atako-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Atako's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Autonomous Agents
- Platform
- Software-as-a-Service
- Workforce
---
