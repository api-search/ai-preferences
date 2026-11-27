---
api_specs:
- filename: edge-delta-access-api-openapi.yml
  format: yaml
  label: Edge Delta Access API
  slug: edge-delta-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-access-api-openapi.yml
- filename: edge-delta-add-source-api-openapi.yml
  format: yaml
  label: Edge Delta Add Source API
  slug: edge-delta-add-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-add-source-api-openapi.yml
- filename: edge-delta-agent-configs-api-openapi.yml
  format: yaml
  label: Edge Delta Agent Configs API
  slug: edge-delta-agent-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-agent-configs-api-openapi.yml
- filename: edge-delta-ai-api-openapi.yml
  format: yaml
  label: Edge Delta AI API
  slug: edge-delta-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-ai-api-openapi.yml
- filename: edge-delta-event-search-api-openapi.yml
  format: yaml
  label: Edge Delta Event Search API
  slug: edge-delta-event-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-event-search-api-openapi.yml
- filename: edge-delta-get-dashboard-api-openapi.yml
  format: yaml
  label: Edge Delta Get Dashboard API
  slug: edge-delta-get-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-dashboard-api-openapi.yml
- filename: edge-delta-get-dashboards-api-openapi.yml
  format: yaml
  label: Edge Delta Get Dashboards API
  slug: edge-delta-get-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-dashboards-api-openapi.yml
- filename: edge-delta-get-metrics-api-openapi.yml
  format: yaml
  label: Edge Delta Get Metrics API
  slug: edge-delta-get-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-get-metrics-api-openapi.yml
- filename: edge-delta-group-members-api-openapi.yml
  format: yaml
  label: Edge Delta Group Members API
  slug: edge-delta-group-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-group-members-api-openapi.yml
- filename: edge-delta-groups-api-openapi.yml
  format: yaml
  label: Edge Delta Groups API
  slug: edge-delta-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-groups-api-openapi.yml
- filename: edge-delta-integrations-api-openapi.yml
  format: yaml
  label: Edge Delta Integrations API
  slug: edge-delta-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-integrations-api-openapi.yml
- filename: edge-delta-log-search-api-openapi.yml
  format: yaml
  label: Edge Delta Log Search API
  slug: edge-delta-log-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-log-search-api-openapi.yml
- filename: edge-delta-lookup-tables-api-openapi.yml
  format: yaml
  label: Edge Delta Lookup Tables API
  slug: edge-delta-lookup-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-lookup-tables-api-openapi.yml
- filename: edge-delta-pattern-stats-api-openapi.yml
  format: yaml
  label: Edge Delta Pattern Stats API
  slug: edge-delta-pattern-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-pattern-stats-api-openapi.yml
- filename: edge-delta-pipeline-api-openapi.yml
  format: yaml
  label: Edge Delta Pipeline API
  slug: edge-delta-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-pipeline-api-openapi.yml
- filename: edge-delta-public-api-openapi.yml
  format: yaml
  label: Edge Delta Public API
  slug: edge-delta-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-public-api-openapi.yml
- filename: edge-delta-rehydrations-api-openapi.yml
  format: yaml
  label: Edge Delta Rehydrations API
  slug: edge-delta-rehydrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-rehydrations-api-openapi.yml
- filename: edge-delta-servedbymcp-api-openapi.yml
  format: yaml
  label: Edge Delta ServedByMCP API
  slug: edge-delta-servedbymcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-servedbymcp-api-openapi.yml
- filename: edge-delta-users-api-openapi.yml
  format: yaml
  label: Edge Delta Users API
  slug: edge-delta-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edge-delta/openapi/edge-delta-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions taken by AI Agents will generally require approval from Customer, however once approved, Customer is solely responsible for the actions taken on Customer’s behalf by the AI Agents.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer consents to the transmission of data, such as log patterns, to Edge Delta’s third-party AI service providers, including OpenAI OpCo, LLC.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://edgedelta.com/llms.txt
    x-probed: https://edgedelta.com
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
name: Edge Delta
provenance_date: '2026-11-09'
provider_name: Edge Delta
provider_slug: edge-delta
slug: edge-delta-ai-preferences
source_date: '2026-11-09'
source_filename: edge-delta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://edgedelta.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Edge Delta\naid: edge-delta\nurl: https://edgedelta.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer consents to the transmission of data, such as log patterns, to Edge Delta’s third-party AI service\n    providers, including OpenAI OpCo, LLC.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions taken by AI Agents will generally require approval from Customer, however once approved, Customer\n    is solely responsible\
  \ for the actions taken on Customer’s behalf by the AI Agents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://edgedelta.com/llms.txt\n  x-probed: https://edgedelta.com\n"
source_yaml_url: https://artifacts.apis.io/edge-delta/ai-preferences/edge-delta-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Edge Delta's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Observability
- Telemetry Pipelines
- Logging
- Metrics
- Tracing
- Monitoring
- DevOps
- SRE
- Artificial Intelligence
---
