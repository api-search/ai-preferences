---
api_specs:
- filename: cuddler-ai-platform-api-api-openapi.yml
  format: yaml
  label: Cuddler Platform API
  slug: cuddler-ai-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuddler-ai/openapi/cuddler-ai-platform-api-api-openapi.yml
- filename: cuddler-ai-platform-ark-api-openapi.yml
  format: yaml
  label: Cuddler Platform Ark API
  slug: cuddler-ai-platform-ark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuddler-ai/openapi/cuddler-ai-platform-ark-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not probe, overload, reverse engineer or copy the API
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
    llms_txt_url: https://cuddler.ai/llms.txt
    x-probed: https://cuddler.ai
  train_ai:
    stance: prohibited
    text: We do not use your Inputs or Outputs to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your Inputs or Outputs to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cuddler
provenance_date: '2026-11-09'
provider_name: Cuddler
provider_slug: cuddler-ai
slug: cuddler-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cuddler-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://platform.cuddler.ai/legal/api-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cuddler\naid: cuddler-ai\nurl: https://platform.cuddler.ai/legal/api-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://cuddler.ai/terms\n  - https://platform.cuddler.ai/legal/api-terms\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Inputs or Outputs to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Inputs or Outputs to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not probe, overload, reverse engineer or copy the API\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cuddler.ai/llms.txt\n  x-probed: https://cuddler.ai\n"
source_yaml_url: https://artifacts.apis.io/cuddler-ai/ai-preferences/cuddler-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Cuddler's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Interactive Storytelling
- Generative Media
- MCP
---
