---
api_specs:
- filename: microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateway Private Endpoint Connections API
  slug: microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-applicationgatewayprivateendpointconnections-api-openapi.yml
- filename: microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateway Private Link Resources API
  slug: microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-applicationgatewayprivatelinkresources-api-openapi.yml
- filename: microsoft-azure-application-gateway-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Subscriptions API
  slug: microsoft-azure-application-gateway-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-subscriptions-api-openapi.yml
- filename: microsoft-azure-application-gateway-webapplicationfirewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Web Application Firewall Policies API
  slug: microsoft-azure-application-gateway-webapplicationfirewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-webapplicationfirewallpolicies-api-openapi.yml
- filename: microsoft-azure-application-gateway-application-gateways-api-openapi.yml
  format: yaml
  label: Azure Application Gateway Application Gateways API
  slug: microsoft-azure-application-gateway-application-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-application-gateway/openapi/microsoft-azure-application-gateway-application-gateways-api-openapi.yml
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
name: Azure Application Gateway
provenance_date: '2026-11-10'
provider_name: Azure Application Gateway
provider_slug: microsoft-azure-application-gateway
slug: microsoft-azure-application-gateway-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-azure-application-gateway-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azure Application Gateway\naid: microsoft-azure-application-gateway\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract\
  \ data from the AI\n    services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://azure.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-application-gateway/ai-preferences/microsoft-azure-application-gateway-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Azure Application Gateway's own page on 2026-11-10.
synthetic: false
tags:
- Layer-7
- Load Balancing
- Reverse Proxy
- WAF
- Microsoft Azure
- Web Application Firewall
---
