---
api_specs:
- filename: resolvedmarkets-com-account-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Account API
  slug: resolvedmarkets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-account-api-openapi.yml
- filename: resolvedmarkets-com-admin-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Admin API
  slug: resolvedmarkets-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-admin-api-openapi.yml
- filename: resolvedmarkets-com-backtest-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Backtest API
  slug: resolvedmarkets-com-backtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-backtest-api-openapi.yml
- filename: resolvedmarkets-com-exchange-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Exchange API
  slug: resolvedmarkets-com-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-exchange-api-openapi.yml
- filename: resolvedmarkets-com-markets-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Markets API
  slug: resolvedmarkets-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-markets-api-openapi.yml
- filename: resolvedmarkets-com-payments-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Payments API
  slug: resolvedmarkets-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-payments-api-openapi.yml
- filename: resolvedmarkets-com-public-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Public API
  slug: resolvedmarkets-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-public-api-openapi.yml
- filename: resolvedmarkets-com-snapshots-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Snapshots API
  slug: resolvedmarkets-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-snapshots-api-openapi.yml
- filename: resolvedmarkets-com-strategies-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Strategies API
  slug: resolvedmarkets-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-strategies-api-openapi.yml
- filename: resolvedmarkets-com-system-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com System API
  slug: resolvedmarkets-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-system-api-openapi.yml
- filename: resolvedmarkets-com-trades-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Trades API
  slug: resolvedmarkets-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-trades-api-openapi.yml
- filename: resolvedmarkets-com-wallets-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Wallets API
  slug: resolvedmarkets-com-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-wallets-api-openapi.yml
- filename: resolvedmarkets-com-webhooks-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Webhooks API
  slug: resolvedmarkets-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: copy, scrape or harvest the Service or its content at scale, by robot or other automated means, without our written permission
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
    llms_txt_url: https://resolvedmarkets.com/llms.txt
    x-probed: https://resolvedmarkets.com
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
name: resolvedmarkets-com
provenance_date: '2026-11-10'
provider_name: resolvedmarkets-com
provider_slug: resolvedmarkets-com
slug: resolvedmarkets-com-ai-preferences
source_date: '2026-11-10'
source_filename: resolvedmarkets-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://resolvedmarkets.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: resolvedmarkets-com\naid: resolvedmarkets-com\nurl: https://resolvedmarkets.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: copy, scrape or harvest the Service or its content at scale, by robot or other automated means, without\n    our written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://resolvedmarkets.com/llms.txt\n  x-probed: https://resolvedmarkets.com\n"
source_yaml_url: https://artifacts.apis.io/resolvedmarkets-com/ai-preferences/resolvedmarkets-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from resolvedmarkets-com's own page on 2026-11-10.
synthetic: false
tags:
- Data
- Finance
- Prediction Markets
- Backtesting
---
