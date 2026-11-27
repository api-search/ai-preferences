---
api_specs:
- filename: ultralytics-assets-api-openapi.yml
  format: yaml
  label: Ultralytics Assets API
  slug: ultralytics-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-assets-api-openapi.yml
- filename: ultralytics-ultralytics-api-openapi.yml
  format: yaml
  label: Ultralytics Ultralytics API
  slug: ultralytics-ultralytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-ultralytics-api-openapi.yml
- filename: ultralytics-agents-api-openapi.yml
  format: yaml
  label: Ultralytics Agents API
  slug: ultralytics-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-agents-api-openapi.yml
- filename: ultralytics-billing-api-openapi.yml
  format: yaml
  label: Ultralytics Billing API
  slug: ultralytics-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-billing-api-openapi.yml
- filename: ultralytics-datasets-api-openapi.yml
  format: yaml
  label: Ultralytics Datasets API
  slug: ultralytics-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-datasets-api-openapi.yml
- filename: ultralytics-deployments-api-openapi.yml
  format: yaml
  label: Ultralytics Deployments API
  slug: ultralytics-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-deployments-api-openapi.yml
- filename: ultralytics-lifecycle-api-openapi.yml
  format: yaml
  label: Ultralytics Lifecycle API
  slug: ultralytics-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-lifecycle-api-openapi.yml
- filename: ultralytics-storage-integrations-api-openapi.yml
  format: yaml
  label: Ultralytics Storage Integrations API
  slug: ultralytics-storage-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-storage-integrations-api-openapi.yml
- filename: ultralytics-training-api-openapi.yml
  format: yaml
  label: Ultralytics Training API
  slug: ultralytics-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-training-api-openapi.yml
- filename: ultralytics-upload-api-openapi.yml
  format: yaml
  label: Ultralytics Upload API
  slug: ultralytics-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralytics/openapi/ultralytics-upload-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: uses automated means - including crawlers, scrapers, spiders, bots, or similar tools - to access, collect, index, or store any data from the Services or any Content, except as expressly permitted by Ultralytics in writing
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
    llms_txt_url: https://www.ultralytics.com/llms.txt
    x-probed: https://www.ultralytics.com
  train_ai:
    stance: conditional
    text: may be used by Ultralytics or by others for any lawful purpose, including training, fine-tuning, evaluating, or improving machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ultralytics
provenance_date: '2026-11-10'
provider_name: Ultralytics
provider_slug: ultralytics
slug: ultralytics-ai-preferences
source_date: '2026-11-10'
source_filename: ultralytics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ultralytics.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ultralytics\naid: ultralytics\nurl: https://www.ultralytics.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: may be used by Ultralytics or by others for any lawful purpose, including training, fine-tuning, evaluating,\n    or improving machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: uses automated means - including crawlers, scrapers, spiders, bots, or similar tools - to access, collect,\n    index,\
  \ or store any data from the Services or any Content, except as expressly permitted by Ultralytics in writing\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ultralytics.com/llms.txt\n  x-probed: https://www.ultralytics.com\n"
source_yaml_url: https://artifacts.apis.io/ultralytics/ai-preferences/ultralytics-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ultralytics's own page on 2026-11-10.
synthetic: false
tags:
- Computer Vision
- Artificial Intelligence
- Machine Learning
- Open Source
- Software-as-a-Service
---
