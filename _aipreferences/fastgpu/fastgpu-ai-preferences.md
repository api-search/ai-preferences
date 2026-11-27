---
api_specs:
- filename: fastgpu-matching-api-openapi.yml
  format: yaml
  label: FastGPU Matching API
  slug: fastgpu-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-matching-api-openapi.yml
- filename: fastgpu-prices-api-openapi.yml
  format: yaml
  label: FastGPU Prices API
  slug: fastgpu-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-prices-api-openapi.yml
- filename: fastgpu-router-api-openapi.yml
  format: yaml
  label: FastGPU Router API
  slug: fastgpu-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgpu/openapi/fastgpu-router-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service, except as expressly permitted by us or by applicable law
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
    llms_txt_url: https://fastgpu.co/llms.txt
    x-probed: https://fastgpu.co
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
name: FastGPU
provenance_date: '2026-11-09'
provider_name: FastGPU
provider_slug: fastgpu
slug: fastgpu-ai-preferences
source_date: '2026-11-09'
source_filename: fastgpu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fastgpu.co/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FastGPU\naid: fastgpu\nurl: https://fastgpu.co/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service,\n    except as expressly permitted by us or by applicable law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://fastgpu.co/llms.txt\n  x-probed: https://fastgpu.co\n"
source_yaml_url: https://artifacts.apis.io/fastgpu/ai-preferences/fastgpu-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FastGPU's own page on 2026-11-09.
synthetic: false
tags:
- Company
- GPU
- Cloud
- Pricing
- Artificial Intelligence
---
