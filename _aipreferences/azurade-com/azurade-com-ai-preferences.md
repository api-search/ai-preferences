---
api_specs:
- filename: azurade-com-account-api-openapi.yml
  format: yaml
  label: Azurade AI Account API
  slug: azurade-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azurade-com/openapi/azurade-com-account-api-openapi.yml
- filename: azurade-com-generations-api-openapi.yml
  format: yaml
  label: Azurade AI Generations API
  slug: azurade-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azurade-com/openapi/azurade-com-generations-api-openapi.yml
- filename: azurade-com-models-api-openapi.yml
  format: yaml
  label: Azurade AI Models API
  slug: azurade-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azurade-com/openapi/azurade-com-models-api-openapi.yml
- filename: azurade-com-prompts-api-openapi.yml
  format: yaml
  label: Azurade AI Prompts API
  slug: azurade-com-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azurade-com/openapi/azurade-com-prompts-api-openapi.yml
- filename: azurade-com-uploads-api-openapi.yml
  format: yaml
  label: Azurade AI Uploads API
  slug: azurade-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azurade-com/openapi/azurade-com-uploads-api-openapi.yml
claim_count: 2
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
    content_signals: true
    llms_txt_url: https://azurade.com/llms.txt
    x-probed: https://azurade.com
  train_ai:
    stance: prohibited
    text: We do not train models on your Prompts or Generated Content.
  train_genai:
    stance: prohibited
    text: We do not train models on your Prompts or Generated Content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Azurade AI
provenance_date: '2026-11-09'
provider_name: Azurade AI
provider_slug: azurade-com
slug: azurade-com-ai-preferences
source_date: '2026-11-09'
source_filename: azurade-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://azurade.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azurade AI\naid: azurade-com\nurl: https://azurade.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on your Prompts or Generated Content.\ntrain_genai:\n  stance: prohibited\n  text: We do not train models on your Prompts or Generated Content.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://azurade.com/llms.txt\n\
  \  x-probed: https://azurade.com\n"
source_yaml_url: https://artifacts.apis.io/azurade-com/ai-preferences/azurade-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Azurade AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Platform
- Creative
---
