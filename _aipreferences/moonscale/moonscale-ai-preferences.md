---
api_specs:
- filename: moonscale-live-avatar-api-openapi.yml
  format: yaml
  label: Moonscale Live Avatar API
  slug: moonscale-live-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonscale/openapi/moonscale-live-avatar-api-openapi.yml
- filename: moonscale-video-generation-api-openapi.yml
  format: yaml
  label: Moonscale Video Generation API
  slug: moonscale-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonscale/openapi/moonscale-video-generation-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://www.moonscale.com
  train_ai:
    stance: allowed
    text: By providing Input, the customer grants VidLab7 the royalty free rights to use the Input (1) to provide the services and (2) to debug and improve the service, including the training of AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Moonscale
provenance_date: '2026-11-10'
provider_name: Moonscale
provider_slug: moonscale
slug: moonscale-ai-preferences
source_date: '2026-11-10'
source_filename: moonscale-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moonscale.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moonscale\naid: moonscale\nurl: https://www.moonscale.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: By providing Input, the customer grants VidLab7 the royalty free rights to use the Input (1) to provide\n    the services and (2) to debug and improve the service, including the training of AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.moonscale.com\n"
source_yaml_url: https://artifacts.apis.io/moonscale/ai-preferences/moonscale-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Moonscale's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Sales
- Sales Automation
- Lead Generation
- AI Agents
- Conversational AI
- CRM
- Video Generation
- Avatars
- Speech
- Germany
---
