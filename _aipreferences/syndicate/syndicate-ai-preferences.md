---
api_specs:
- filename: syndicate-api-key-manager-admin-api-openapi.yml
  format: yaml
  label: Syndicate api-key-manager > admin API
  slug: syndicate-api-key-manager-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-api-key-manager-admin-api-openapi.yml
- filename: syndicate-call-api-openapi.yml
  format: yaml
  label: Syndicate Call API
  slug: syndicate-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-call-api-openapi.yml
- filename: syndicate-transact-api-openapi.yml
  format: yaml
  label: Syndicate Transact API
  slug: syndicate-transact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-transact-api-openapi.yml
- filename: syndicate-wallet-api-openapi.yml
  format: yaml
  label: Syndicate Wallet API
  slug: syndicate-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syndicate/openapi/syndicate-wallet-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any web pages contained in the Site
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://syndicate.io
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
name: Syndicate
provenance_date: '2026-11-10'
provider_name: Syndicate
provider_slug: syndicate
slug: syndicate-ai-preferences
source_date: '2026-11-10'
source_filename: syndicate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://syndicate.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Syndicate\naid: syndicate\nurl: https://syndicate.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data\n    from any web pages contained in the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://syndicate.io\n"
source_yaml_url: https://artifacts.apis.io/syndicate/ai-preferences/syndicate-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Syndicate's own page on 2026-11-10.
synthetic: false
tags:
- Blockchain
- Web3
- Ethereum
- Transaction
- Wallets
- EVM
- Infrastructure
- Signing
- Webhook
- Cryptography
---
