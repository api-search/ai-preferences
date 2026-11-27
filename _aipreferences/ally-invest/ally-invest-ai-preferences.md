---
api_specs:
- filename: ally-invest-accounts-api-openapi.yml
  format: yaml
  label: Ally Invest Accounts API
  slug: ally-invest-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-accounts-api-openapi.yml
- filename: ally-invest-market-data-api-openapi.yml
  format: yaml
  label: Ally Invest Market Data API
  slug: ally-invest-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-market-data-api-openapi.yml
- filename: ally-invest-member-api-openapi.yml
  format: yaml
  label: Ally Invest Member API
  slug: ally-invest-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-member-api-openapi.yml
- filename: ally-invest-orders-api-openapi.yml
  format: yaml
  label: Ally Invest Orders API
  slug: ally-invest-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-orders-api-openapi.yml
- filename: ally-invest-utilities-api-openapi.yml
  format: yaml
  label: Ally Invest Utilities API
  slug: ally-invest-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-utilities-api-openapi.yml
- filename: ally-invest-watchlists-api-openapi.yml
  format: yaml
  label: Ally Invest Watchlists API
  slug: ally-invest-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ally-invest/openapi/ally-invest-watchlists-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The User Platform must not incorporate any functionality that permits algorithmic trading, automated order entry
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
    llms_txt_url: https://www.ally.com/llms.txt
    x-probed: https://www.ally.com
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
name: Ally Invest
provenance_date: '2026-11-09'
provider_name: Ally Invest
provider_slug: ally-invest
slug: ally-invest-ai-preferences
source_date: '2026-11-09'
source_filename: ally-invest-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ally.com/content/dam/pdf/invest/api-agreement.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ally Invest\naid: ally-invest\nurl: https://www.ally.com/content/dam/pdf/invest/api-agreement.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The User Platform must not incorporate any functionality that permits algorithmic trading, automated order\n    entry\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.ally.com/llms.txt\n  x-probed: https://www.ally.com\n"
source_yaml_url: https://artifacts.apis.io/ally-invest/ai-preferences/ally-invest-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ally Invest's own page on 2026-11-09.
synthetic: false
tags:
- Brokerage
- Investing
- Trading
- Finance
- Stocks
- Options
- Market Data
- Self-Directed
- Financial Services
---
