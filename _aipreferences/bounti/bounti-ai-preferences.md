---
api_specs:
- filename: bounti-llms-full-txt-api-openapi.yml
  format: yaml
  label: Bounti Llms Full.txt API
  slug: bounti-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounti/openapi/bounti-llms-full-txt-api-openapi.yml
- filename: bounti-llms-txt-api-openapi.yml
  format: yaml
  label: Bounti Llms.txt API
  slug: bounti-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bounti/openapi/bounti-llms-txt-api-openapi.yml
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
    llms_txt_url: https://bounti.ai/llms.txt
    x-probed: https://bounti.ai
  train_ai:
    stance: allowed
    text: for Bounti's business purposes, including without limitation to train and/or improve the Platform
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bounti
provenance_date: '2026-11-09'
provider_name: Bounti
provider_slug: bounti
slug: bounti-ai-preferences
source_date: '2026-11-09'
source_filename: bounti-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bounti.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bounti\naid: bounti\nurl: https://bounti.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: for Bounti's business purposes, including without limitation to train and/or improve the Platform\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bounti.ai/llms.txt\n  x-probed: https://bounti.ai\n"
source_yaml_url: https://artifacts.apis.io/bounti/ai-preferences/bounti-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Bounti's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- Artificial Intelligence
- Marketing
- Sales Enablement
- Virtual Staging
- Content Generation
- AI Agents
---
