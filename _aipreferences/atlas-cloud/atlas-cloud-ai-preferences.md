---
api_specs:
- filename: atlas-cloud-balance-api-openapi.yml
  format: yaml
  label: Atlas Cloud Balance API
  slug: atlas-cloud-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-balance-api-openapi.yml
- filename: atlas-cloud-completions-api-openapi.yml
  format: yaml
  label: Atlas Cloud Completions API
  slug: atlas-cloud-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-completions-api-openapi.yml
- filename: atlas-cloud-images-api-openapi.yml
  format: yaml
  label: Atlas Cloud Images API
  slug: atlas-cloud-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-images-api-openapi.yml
- filename: atlas-cloud-messages-api-openapi.yml
  format: yaml
  label: Atlas Cloud Messages API
  slug: atlas-cloud-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-messages-api-openapi.yml
- filename: atlas-cloud-model-api-openapi.yml
  format: yaml
  label: Atlas Cloud Model API
  slug: atlas-cloud-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-model-api-openapi.yml
- filename: atlas-cloud-model-costs-api-openapi.yml
  format: yaml
  label: Atlas Cloud Model Costs API
  slug: atlas-cloud-model-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-model-costs-api-openapi.yml
- filename: atlas-cloud-model-usage-api-openapi.yml
  format: yaml
  label: Atlas Cloud Model Usage API
  slug: atlas-cloud-model-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-model-usage-api-openapi.yml
- filename: atlas-cloud-v1beta-api-openapi.yml
  format: yaml
  label: Atlas Cloud V1Beta API
  slug: atlas-cloud-v1beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-v1beta-api-openapi.yml
- filename: atlas-cloud-webhooks-api-openapi.yml
  format: yaml
  label: Atlas Cloud Webhooks API
  slug: atlas-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-webhooks-api-openapi.yml
- filename: atlas-cloud-chat-completions-api-openapi.yml
  format: yaml
  label: Atlas Cloud Chat Completions API
  slug: atlas-cloud-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-cloud/openapi/atlas-cloud-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: use buying agents
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.atlascloud.ai/llms.txt
    x-probed: https://www.atlascloud.ai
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
name: Atlas Cloud
provenance_date: '2026-11-09'
provider_name: Atlas Cloud
provider_slug: atlas-cloud
slug: atlas-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: atlas-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atlascloud.ai/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atlas Cloud\naid: atlas-cloud\nurl: https://www.atlascloud.ai/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means\nagent_purchases:\n  stance: prohibited\n  text: use buying agents\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.atlascloud.ai/llms.txt\n  x-probed:\
  \ https://www.atlascloud.ai\n"
source_yaml_url: https://artifacts.apis.io/atlas-cloud/ai-preferences/atlas-cloud-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Atlas Cloud's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Model Routing
- Image Generation
- Video Generation
- Inference
- GPU Cloud
- MCP
---
