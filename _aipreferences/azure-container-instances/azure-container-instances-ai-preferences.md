---
api_specs:
- filename: azure-container-instances-operations-api-openapi.yml
  format: yaml
  label: Azure Container Instances Operations API
  slug: azure-container-instances-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-instances/openapi/azure-container-instances-operations-api-openapi.yml
- filename: azure-container-instances-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Container Instances Subscriptions API
  slug: azure-container-instances-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-instances/openapi/azure-container-instances-subscriptions-api-openapi.yml
- filename: azure-container-instances-sandboxgroups-api-openapi.yml
  format: yaml
  label: Azure Container Instances Sandbox Groups API
  slug: azure-container-instances-sandboxgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-instances/openapi/azure-container-instances-sandboxgroups-api-openapi.yml
- filename: azure-container-instances-container-groups-api-openapi.yml
  format: yaml
  label: Azure Container Instances Container Groups API
  slug: azure-container-instances-container-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-container-instances/openapi/azure-container-instances-container-groups-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    x-probed: https://azure.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Azure Container Instances
provenance_date: '2026-11-09'
provider_name: Azure Container Instances
provider_slug: azure-container-instances
slug: azure-container-instances-ai-preferences
source_date: '2026-11-09'
source_filename: azure-container-instances-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azure Container Instances\naid: azure-container-instances\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from\
  \ the AI\n    services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://azure.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/azure-container-instances/ai-preferences/azure-container-instances-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Azure Container Instances's own page on 2026-11-09.
synthetic: false
tags:
- Microsoft Azure
- Cloud
- Container Instances
- Containers
- Microsoft
- Serverless
---
