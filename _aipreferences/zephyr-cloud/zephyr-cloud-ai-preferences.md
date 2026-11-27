---
api_specs:
- filename: zephyr-cloud-content-api-openapi.yml
  format: yaml
  label: Zephyr Cloud Content API
  slug: zephyr-cloud-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephyr-cloud/openapi/zephyr-cloud-content-api-openapi.yml
- filename: zephyr-cloud-discovery-api-openapi.yml
  format: yaml
  label: Zephyr Cloud Discovery API
  slug: zephyr-cloud-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephyr-cloud/openapi/zephyr-cloud-discovery-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Builds and deployments that run without a person directing each one, such as CI/CD pipelines, scripts, and bots, must authenticate with CI or service tokens issued to your organization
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
    llms_txt_url: https://zephyr-cloud.io/llms.txt
    x-probed: https://zephyr-cloud.io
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
name: Zephyr Cloud
provenance_date: '2026-11-10'
provider_name: Zephyr Cloud
provider_slug: zephyr-cloud
slug: zephyr-cloud-ai-preferences
source_date: '2026-11-10'
source_filename: zephyr-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zephyr-cloud.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zephyr Cloud\naid: zephyr-cloud\nurl: https://zephyr-cloud.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Builds and deployments that run without a person directing each one, such as CI/CD pipelines, scripts, and\n    bots, must authenticate with CI or service tokens issued to your organization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://zephyr-cloud.io/llms.txt\n  x-probed: https://zephyr-cloud.io\n"
source_yaml_url: https://artifacts.apis.io/zephyr-cloud/ai-preferences/zephyr-cloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Zephyr Cloud's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cloud
- Deployment
- DevOps
- Platform
---
