---
api_specs:
- filename: runpod-billing-api-openapi.yml
  format: yaml
  label: RunPod Billing API
  slug: runpod-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-billing-api-openapi.yml
- filename: runpod-containerregistryauth-api-openapi.yml
  format: yaml
  label: RunPod Containerregistryauth API
  slug: runpod-containerregistryauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-containerregistryauth-api-openapi.yml
- filename: runpod-docs-api-openapi.yml
  format: yaml
  label: RunPod Docs API
  slug: runpod-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-docs-api-openapi.yml
- filename: runpod-endpoints-api-openapi.yml
  format: yaml
  label: RunPod Endpoints API
  slug: runpod-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-endpoints-api-openapi.yml
- filename: runpod-openapi-json-api-openapi.yml
  format: yaml
  label: RunPod Openapi.json API
  slug: runpod-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-openapi-json-api-openapi.yml
- filename: runpod-pods-api-openapi.yml
  format: yaml
  label: RunPod Pods API
  slug: runpod-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-pods-api-openapi.yml
- filename: runpod-templates-api-openapi.yml
  format: yaml
  label: RunPod Templates API
  slug: runpod-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-templates-api-openapi.yml
- filename: runpod-network-volumes-api-openapi.yml
  format: yaml
  label: RunPod Network Volumes API
  slug: runpod-network-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpod/openapi/runpod-network-volumes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or use the Site or the Service through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.runpod.io/llms.txt
    x-probed: https://runpod.io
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
name: RunPod
provenance_date: '2026-11-10'
provider_name: RunPod
provider_slug: runpod
slug: runpod-ai-preferences
source_date: '2026-11-10'
source_filename: runpod-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.runpod.io/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RunPod\naid: runpod\nurl: https://www.runpod.io/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: access or use the Site or the Service through automated or non-human means, whether through a bot, script\n    or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing\
  \ agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.runpod.io/llms.txt\n  x-probed: https://runpod.io\n"
source_yaml_url: https://artifacts.apis.io/runpod/ai-preferences/runpod-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from RunPod's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Cloud
- Compute
- GPU
- Inference
- Machine Learning
- Serverless
---
