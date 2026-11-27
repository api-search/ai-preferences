---
api_specs:
- filename: datakoot-com-base-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Base Intel API
  slug: datakoot-com-base-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-base-intel-api-openapi.yml
- filename: datakoot-com-domain-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Domain Intel API
  slug: datakoot-com-domain-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-domain-intel-api-openapi.yml
- filename: datakoot-com-economy-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Economy Intel API
  slug: datakoot-com-economy-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-economy-intel-api-openapi.yml
- filename: datakoot-com-filings-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Filings Intel API
  slug: datakoot-com-filings-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-filings-intel-api-openapi.yml
- filename: datakoot-com-koot-api-openapi.yml
  format: yaml
  label: datakoot-com Koot API
  slug: datakoot-com-koot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-koot-api-openapi.yml
- filename: datakoot-com-market-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Market Intel API
  slug: datakoot-com-market-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-market-intel-api-openapi.yml
- filename: datakoot-com-package-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Package Intel API
  slug: datakoot-com-package-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-package-intel-api-openapi.yml
- filename: datakoot-com-regulatory-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Regulatory Intel API
  slug: datakoot-com-regulatory-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-regulatory-intel-api-openapi.yml
- filename: datakoot-com-security-intel-api-openapi.yml
  format: yaml
  label: datakoot-com Security Intel API
  slug: datakoot-com-security-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-security-intel-api-openapi.yml
- filename: datakoot-com-weather-geo-api-openapi.yml
  format: yaml
  label: datakoot-com Weather & Geo API
  slug: datakoot-com-weather-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datakoot-com/openapi/datakoot-com-weather-geo-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Automated agent access is expected and welcome, within the plan limits.
  agent_onboarding:
    stance: allowed
    text: The free tier allows 100 keyless calls per UTC day, counted per caller with no signup.
  agent_purchases:
    stance: allowed
    text: any tool call can be paid for individually through the x402 protocol at x402.datakoot.com
  ai_use:
    stance: allowed
    text: delivered in a form AI agents can use directly
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://datakoot.com/llms.txt
    x-probed: https://datakoot.com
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
name: datakoot-com
provenance_date: '2026-11-09'
provider_name: datakoot-com
provider_slug: datakoot-com
slug: datakoot-com-ai-preferences
source_date: '2026-11-09'
source_filename: datakoot-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://datakoot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: datakoot-com\naid: datakoot-com\nurl: https://datakoot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: delivered in a form AI agents can use directly\nagent_onboarding:\n  stance: allowed\n  text: The free tier allows 100 keyless calls per UTC day, counted per caller with no signup.\nagent_actions:\n  stance: allowed\n  text: Automated agent access is expected and welcome, within the plan limits.\nagent_purchases:\n  stance: allowed\n  text: any tool call can be paid for individually through\
  \ the x402 protocol at x402.datakoot.com\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://datakoot.com/llms.txt\n  x-probed: https://datakoot.com\n"
source_yaml_url: https://artifacts.apis.io/datakoot-com/ai-preferences/datakoot-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from datakoot-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Artificial Intelligence
- Real-Time
- MCP
- Security
---
