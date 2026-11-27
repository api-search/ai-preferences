---
api_specs:
- filename: getlulu-dev-c-api-openapi.yml
  format: yaml
  label: getlulu-dev C API
  slug: getlulu-dev-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-c-api-openapi.yml
- filename: getlulu-dev-campaigns-api-openapi.yml
  format: yaml
  label: getlulu-dev Campaigns API
  slug: getlulu-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-campaigns-api-openapi.yml
- filename: getlulu-dev-cron-api-openapi.yml
  format: yaml
  label: getlulu-dev Cron API
  slug: getlulu-dev-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-cron-api-openapi.yml
- filename: getlulu-dev-health-api-openapi.yml
  format: yaml
  label: getlulu-dev Health API
  slug: getlulu-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-health-api-openapi.yml
- filename: getlulu-dev-i-api-openapi.yml
  format: yaml
  label: getlulu-dev I API
  slug: getlulu-dev-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-i-api-openapi.yml
- filename: getlulu-dev-install-md-api-openapi.yml
  format: yaml
  label: getlulu-dev Install.md API
  slug: getlulu-dev-install-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-install-md-api-openapi.yml
- filename: getlulu-dev-postback-api-openapi.yml
  format: yaml
  label: getlulu-dev Postback API
  slug: getlulu-dev-postback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-postback-api-openapi.yml
- filename: getlulu-dev-publishers-api-openapi.yml
  format: yaml
  label: getlulu-dev Publishers API
  slug: getlulu-dev-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-publishers-api-openapi.yml
- filename: getlulu-dev-readme-sponsor-api-openapi.yml
  format: yaml
  label: getlulu-dev Readme Sponsor API
  slug: getlulu-dev-readme-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-readme-sponsor-api-openapi.yml
- filename: getlulu-dev-reports-api-openapi.yml
  format: yaml
  label: getlulu-dev Reports API
  slug: getlulu-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-reports-api-openapi.yml
- filename: getlulu-dev-rewards-api-openapi.yml
  format: yaml
  label: getlulu-dev Rewards API
  slug: getlulu-dev-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-rewards-api-openapi.yml
- filename: getlulu-dev-slot-api-openapi.yml
  format: yaml
  label: getlulu-dev Slot API
  slug: getlulu-dev-slot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-slot-api-openapi.yml
- filename: getlulu-dev-telemetry-api-openapi.yml
  format: yaml
  label: getlulu-dev Telemetry API
  slug: getlulu-dev-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlulu-dev/openapi/getlulu-dev-telemetry-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse engineer, scrape, or interfere with the operation of Lulu Ads.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The host AI model decides, on its own judgment, whether the field is relevant enough to surface
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://getlulu.dev/llms.txt
    x-probed: https://getlulu.dev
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
name: getlulu-dev
provenance_date: '2026-11-09'
provider_name: getlulu-dev
provider_slug: getlulu-dev
slug: getlulu-dev-ai-preferences
source_date: '2026-11-09'
source_filename: getlulu-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getlulu.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: getlulu-dev\naid: getlulu-dev\nurl: https://getlulu.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The host AI model decides, on its own judgment, whether the field is relevant enough to surface\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse engineer, scrape, or interfere with the operation of Lulu Ads.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://getlulu.dev/llms.txt\n  x-probed: https://getlulu.dev\n"
source_yaml_url: https://artifacts.apis.io/getlulu-dev/ai-preferences/getlulu-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from getlulu-dev's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Monetization
- Artificial Intelligence
- MCP
- Software-as-a-Service
---
