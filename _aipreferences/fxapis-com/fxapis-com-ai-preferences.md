---
api_specs:
- filename: fxapis-com-accounts-api-openapi.yml
  format: yaml
  label: fxapis-com Accounts API
  slug: fxapis-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-accounts-api-openapi.yml
- filename: fxapis-com-alerts-api-openapi.yml
  format: yaml
  label: fxapis-com Alerts API
  slug: fxapis-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-alerts-api-openapi.yml
- filename: fxapis-com-api-keys-api-openapi.yml
  format: yaml
  label: fxapis-com API keys API
  slug: fxapis-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-api-keys-api-openapi.yml
- filename: fxapis-com-billing-api-openapi.yml
  format: yaml
  label: fxapis-com Billing API
  slug: fxapis-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-billing-api-openapi.yml
- filename: fxapis-com-copy-trading-api-openapi.yml
  format: yaml
  label: fxapis-com Copy trading API
  slug: fxapis-com-copy-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-copy-trading-api-openapi.yml
- filename: fxapis-com-events-api-openapi.yml
  format: yaml
  label: fxapis-com Events API
  slug: fxapis-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-events-api-openapi.yml
- filename: fxapis-com-health-api-openapi.yml
  format: yaml
  label: fxapis-com Health API
  slug: fxapis-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-health-api-openapi.yml
- filename: fxapis-com-history-api-openapi.yml
  format: yaml
  label: fxapis-com History API
  slug: fxapis-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-history-api-openapi.yml
- filename: fxapis-com-instruments-api-openapi.yml
  format: yaml
  label: fxapis-com Instruments API
  slug: fxapis-com-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-instruments-api-openapi.yml
- filename: fxapis-com-lifecycle-api-openapi.yml
  format: yaml
  label: fxapis-com Lifecycle API
  slug: fxapis-com-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-lifecycle-api-openapi.yml
- filename: fxapis-com-market-data-api-openapi.yml
  format: yaml
  label: fxapis-com Market data API
  slug: fxapis-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-market-data-api-openapi.yml
- filename: fxapis-com-members-api-openapi.yml
  format: yaml
  label: fxapis-com Members API
  slug: fxapis-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-members-api-openapi.yml
- filename: fxapis-com-trading-api-openapi.yml
  format: yaml
  label: fxapis-com Trading API
  slug: fxapis-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-trading-api-openapi.yml
- filename: fxapis-com-waves-api-openapi.yml
  format: yaml
  label: fxapis-com Waves API
  slug: fxapis-com-waves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-waves-api-openapi.yml
- filename: fxapis-com-webhooks-api-openapi.yml
  format: yaml
  label: fxapis-com Webhooks API
  slug: fxapis-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-webhooks-api-openapi.yml
- filename: fxapis-com-workspace-api-openapi.yml
  format: yaml
  label: fxapis-com Workspace API
  slug: fxapis-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxapis-com/openapi/fxapis-com-workspace-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Trading stays off until you turn it on for each account with a two-factor code
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You choose the AI assistant you connect and what you ask it to do; it is provided by a third party under its own terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://fxapis.com/llms.txt
    x-probed: https://fxapis.com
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
name: fxapis-com
provenance_date: '2026-11-09'
provider_name: fxapis-com
provider_slug: fxapis-com
slug: fxapis-com-ai-preferences
source_date: '2026-11-09'
source_filename: fxapis-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fxapis.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: fxapis-com\naid: fxapis-com\nurl: https://fxapis.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You choose the AI assistant you connect and what you ask it to do; it is provided by a third party under\n    its own terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Trading stays off until you turn it on for each account with a two-factor code\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fxapis.com/llms.txt\n  x-probed: https://fxapis.com\n"
source_yaml_url: https://artifacts.apis.io/fxapis-com/ai-preferences/fxapis-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from fxapis-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Trading
- MT5
- Cloud
---
