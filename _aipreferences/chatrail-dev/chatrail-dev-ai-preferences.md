---
api_specs:
- filename: chatrail-dev-ai-api-openapi.yml
  format: yaml
  label: chatrail-dev AI API
  slug: chatrail-dev-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-ai-api-openapi.yml
- filename: chatrail-dev-auth-api-openapi.yml
  format: yaml
  label: chatrail-dev Auth API
  slug: chatrail-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-auth-api-openapi.yml
- filename: chatrail-dev-billing-api-openapi.yml
  format: yaml
  label: chatrail-dev Billing API
  slug: chatrail-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-billing-api-openapi.yml
- filename: chatrail-dev-connections-api-openapi.yml
  format: yaml
  label: chatrail-dev Connections API
  slug: chatrail-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-connections-api-openapi.yml
- filename: chatrail-dev-groups-api-openapi.yml
  format: yaml
  label: chatrail-dev Groups API
  slug: chatrail-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-groups-api-openapi.yml
- filename: chatrail-dev-internal-api-openapi.yml
  format: yaml
  label: chatrail-dev Internal API
  slug: chatrail-dev-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-internal-api-openapi.yml
- filename: chatrail-dev-mcp-api-openapi.yml
  format: yaml
  label: chatrail-dev MCP API
  slug: chatrail-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-mcp-api-openapi.yml
- filename: chatrail-dev-messages-api-openapi.yml
  format: yaml
  label: chatrail-dev Messages API
  slug: chatrail-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-messages-api-openapi.yml
- filename: chatrail-dev-operational-api-openapi.yml
  format: yaml
  label: chatrail-dev Operational API
  slug: chatrail-dev-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-operational-api-openapi.yml
- filename: chatrail-dev-opt-outs-api-openapi.yml
  format: yaml
  label: chatrail-dev Opt Outs API
  slug: chatrail-dev-opt-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-opt-outs-api-openapi.yml
- filename: chatrail-dev-schedules-api-openapi.yml
  format: yaml
  label: chatrail-dev Schedules API
  slug: chatrail-dev-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-schedules-api-openapi.yml
- filename: chatrail-dev-team-api-openapi.yml
  format: yaml
  label: chatrail-dev Team API
  slug: chatrail-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-team-api-openapi.yml
- filename: chatrail-dev-webhooks-api-openapi.yml
  format: yaml
  label: chatrail-dev Webhooks API
  slug: chatrail-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-webhooks-api-openapi.yml
- filename: chatrail-dev-workspace-api-openapi.yml
  format: yaml
  label: chatrail-dev Workspace API
  slug: chatrail-dev-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-workspace-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI is off by default and stays off until you add a model-provider credential and enable a policy for a specific connection. When enabled, message content and any context you attach are sent to the provider you chose, under that provider’s terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.chatrail.dev/llms.txt
    x-probed: https://chatrail.dev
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
name: chatrail-dev
provenance_date: '2026-11-09'
provider_name: chatrail-dev
provider_slug: chatrail-dev
slug: chatrail-dev-ai-preferences
source_date: '2026-11-09'
source_filename: chatrail-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chatrail.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: chatrail-dev\naid: chatrail-dev\nurl: https://www.chatrail.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI is off by default and stays off until you add a model-provider credential and enable a policy for a specific\n    connection. When enabled, message content and any context you attach are sent to the provider you chose, under\n    that provider’s terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.chatrail.dev/llms.txt\n  x-probed: https://chatrail.dev\n"
source_yaml_url: https://artifacts.apis.io/chatrail-dev/ai-preferences/chatrail-dev-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from chatrail-dev's own page on 2026-11-09.
synthetic: false
tags:
- WhatsApp
- Messaging
- Artificial Intelligence
- Developers
---
