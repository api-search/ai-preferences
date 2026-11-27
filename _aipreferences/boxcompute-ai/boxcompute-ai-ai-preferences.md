---
api_specs:
- filename: boxcompute-ai-openapi.yml
  format: yaml
  label: BoxCompute Customer Sandbox API
  slug: boxcompute-customer-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boxcompute-ai/openapi/boxcompute-ai-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for activity on your account, including what your agents and API keys do.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You let us host, copy, process and transmit your content only as needed to run, secure and support the service, including sending it to the model providers that handle your requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://boxcompute.ai/llms.txt
    x-probed: https://boxcompute.ai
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
name: BoxCompute
provenance_date: '2026-11-09'
provider_name: BoxCompute
provider_slug: boxcompute-ai
slug: boxcompute-ai-ai-preferences
source_date: '2026-11-09'
source_filename: boxcompute-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://boxcompute.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BoxCompute\naid: boxcompute-ai\nurl: https://boxcompute.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You let us host, copy, process and transmit your content only as needed to run, secure and support the service,\n    including sending it to the model providers that handle your requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for activity on your account, including what your agents and API keys do.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://boxcompute.ai/llms.txt\n  x-probed: https://boxcompute.ai\n"
source_yaml_url: https://artifacts.apis.io/boxcompute-ai/ai-preferences/boxcompute-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BoxCompute's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Pay-as-you-go
- Sandbox
---
