---
api_specs:
- filename: azure-service-bus-namespaces-api-openapi.yml
  format: yaml
  label: Azure Service Bus Namespaces API
  slug: azure-service-bus-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-namespaces-api-openapi.yml
- filename: azure-service-bus-queues-api-openapi.yml
  format: yaml
  label: Azure Service Bus Queues API
  slug: azure-service-bus-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-queues-api-openapi.yml
- filename: azure-service-bus-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Service Bus Subscriptions API
  slug: azure-service-bus-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-subscriptions-api-openapi.yml
- filename: azure-service-bus-topics-api-openapi.yml
  format: yaml
  label: Azure Service Bus Topics API
  slug: azure-service-bus-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-topics-api-openapi.yml
- filename: azure-service-bus-armdisasterrecoveries-api-openapi.yml
  format: yaml
  label: Azure Service Bus Arm Disaster Recoveries API
  slug: azure-service-bus-armdisasterrecoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-armdisasterrecoveries-api-openapi.yml
- filename: azure-service-bus-disasterrecoveryconfigs-api-openapi.yml
  format: yaml
  label: Azure Service Bus Disaster Recovery Configs API
  slug: azure-service-bus-disasterrecoveryconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-disasterrecoveryconfigs-api-openapi.yml
- filename: azure-service-bus-migrationconfigs-api-openapi.yml
  format: yaml
  label: Azure Service Bus Migration Configs API
  slug: azure-service-bus-migrationconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-migrationconfigs-api-openapi.yml
- filename: azure-service-bus-namespaces-authorizationrule-api-openapi.yml
  format: yaml
  label: Azure Service Bus Namespaces AuthorizationRule API
  slug: azure-service-bus-namespaces-authorizationrule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-namespaces-authorizationrule-api-openapi.yml
- filename: azure-service-bus-networksecurityperimeterconfigurations-api-openapi.yml
  format: yaml
  label: Azure Service Bus Network Security Perimeter Configurations API
  slug: azure-service-bus-networksecurityperimeterconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-networksecurityperimeterconfigurations-api-openapi.yml
- filename: azure-service-bus-operations-api-openapi.yml
  format: yaml
  label: Azure Service Bus Operations API
  slug: azure-service-bus-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-operations-api-openapi.yml
- filename: azure-service-bus-rules-api-openapi.yml
  format: yaml
  label: Azure Service Bus Rules API
  slug: azure-service-bus-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-rules-api-openapi.yml
- filename: azure-service-bus-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Azure Service Bus Private Endpoint Connections API
  slug: azure-service-bus-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-service-bus/openapi/azure-service-bus-private-endpoint-connections-api-openapi.yml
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
    x-probed: https://www.microsoft.com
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
name: Azure Service Bus
provenance_date: '2026-11-09'
provider_name: Azure Service Bus
provider_slug: azure-service-bus
slug: azure-service-bus-ai-preferences
source_date: '2026-11-09'
source_filename: azure-service-bus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Azure Service Bus\naid: azure-service-bus\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n   \
  \ services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/azure-service-bus/ai-preferences/azure-service-bus-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Azure Service Bus's own page on 2026-11-09.
synthetic: false
tags:
- Microsoft Azure
- Cloud
- Enterprise
- Message Broker
- Messaging
- Pub/Sub
- Queues
- Real-Time
---
