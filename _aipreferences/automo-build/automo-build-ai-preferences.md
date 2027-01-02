---
api_specs:
- filename: automo-build-agent-api-openapi.yml
  format: yaml
  label: Automo Agent API
  slug: automo-build-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-api-openapi.yml
- filename: automo-build-mcp-api-openapi.yml
  format: yaml
  label: Automo MCP API
  slug: automo-build-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-mcp-api-openapi.yml
- filename: automo-build-oauth-api-openapi.yml
  format: yaml
  label: Automo OAuth API
  slug: automo-build-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-oauth-api-openapi.yml
- filename: automo-build-openapi-json-api-openapi.yml
  format: yaml
  label: Automo Openapi.json API
  slug: automo-build-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-openapi-json-api-openapi.yml
- filename: automo-build-well-known-api-openapi.yml
  format: yaml
  label: Automo .well Known API
  slug: automo-build-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-well-known-api-openapi.yml
- filename: automo-build-agent-access-pilot-api-openapi.yml
  format: yaml
  label: Automo Agent Access pilot API
  slug: automo-build-agent-access-pilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-access-pilot-api-openapi.yml
- filename: automo-build-agent-health-free-api-openapi.yml
  format: yaml
  label: Automo Agent health (free) API
  slug: automo-build-agent-health-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-health-free-api-openapi.yml
- filename: automo-build-health-api-openapi.yml
  format: yaml
  label: Automo Health API
  slug: automo-build-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-health-api-openapi.yml
- filename: automo-build-ip-api-openapi.yml
  format: yaml
  label: Automo Ip API
  slug: automo-build-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-ip-api-openapi.yml
- filename: automo-build-keys-api-openapi.yml
  format: yaml
  label: Automo Keys API
  slug: automo-build-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-keys-api-openapi.yml
- filename: automo-build-probe-me-api-openapi.yml
  format: yaml
  label: Automo Probe Me API
  slug: automo-build-probe-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-probe-me-api-openapi.yml
- filename: automo-build-trace-api-openapi.yml
  format: yaml
  label: Automo Trace API
  slug: automo-build-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-trace-api-openapi.yml
- filename: automo-build-usage-api-openapi.yml
  format: yaml
  label: Automo Usage API
  slug: automo-build-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-usage-api-openapi.yml
- filename: automo-build-utils-api-openapi.yml
  format: yaml
  label: Automo Utils API
  slug: automo-build-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-utils-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://automo.build/llms.txt
    x-probed: https://automo.build
  train_ai:
    stance: conditional
    text: Unless your enterprise agreement states otherwise, we may use AI inputs and outputs in aggregated or de-identified form to improve our models and Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Automo
provenance_date: '2026-11-09'
provider_name: Automo
provider_slug: automo-build
slug: automo-build-ai-preferences
source_date: '2026-11-09'
source_filename: automo-build-ai-preferences.yml
source_heading: AI Preferences
source_page: https://automo.build/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Automo\naid: automo-build\nurl: https://automo.build/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless your enterprise agreement states otherwise, we may use AI inputs and outputs in aggregated or de-identified\n    form to improve our models and Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://automo.build/llms.txt\n  x-probed: https://automo.build\n"
source_yaml_url: https://artifacts.apis.io/automo-build/ai-preferences/automo-build-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Automo's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Low-Code
- Automation
- Software Development
---
