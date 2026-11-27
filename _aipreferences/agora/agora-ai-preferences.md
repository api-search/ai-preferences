---
api_specs:
- filename: agora-accounts-api-openapi.yml
  format: yaml
  label: Agora Accounts API
  slug: agora-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora/openapi/agora-accounts-api-openapi.yml
- filename: agora-auth-api-openapi.yml
  format: yaml
  label: Agora Auth API
  slug: agora-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora/openapi/agora-auth-api-openapi.yml
- filename: agora-metrics-api-openapi.yml
  format: yaml
  label: Agora Metrics API
  slug: agora-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora/openapi/agora-metrics-api-openapi.yml
- filename: agora-routes-api-openapi.yml
  format: yaml
  label: Agora Routes API
  slug: agora-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora/openapi/agora-routes-api-openapi.yml
- filename: agora-transactions-api-openapi.yml
  format: yaml
  label: Agora Transactions API
  slug: agora-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora/openapi/agora-transactions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Without Agora’s prior written consent, use any robot, spider, or other automatic device, process, or means to access the Platform or Services for any purpose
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
    llms_txt_url: https://www.agora.finance/llms.txt
    x-probed: https://www.agora.finance
  train_ai:
    stance: prohibited
    text: Use any content available on or via the Platform or Services, any portion thereof, or any output generated, for training any machine learning or artificial intelligence tool, software or platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agora
provenance_date: '2026-11-09'
provider_name: Agora
provider_slug: agora
slug: agora-ai-preferences
source_date: '2026-11-09'
source_filename: agora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://static.agora.finance/termsofuse.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agora\naid: agora\nurl: https://static.agora.finance/termsofuse.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use any content available on or via the Platform or Services, any portion thereof, or any output generated,\n    for training any machine learning or artificial intelligence tool, software or platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Without Agora’s prior written consent, use any robot, spider, or\
  \ other automatic device, process, or means\n    to access the Platform or Services for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.agora.finance/llms.txt\n  x-probed: https://www.agora.finance\n"
source_yaml_url: https://artifacts.apis.io/agora/ai-preferences/agora-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Agora's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Stablecoins
- Digital Dollar
- Payments
- Cryptocurrency
- Blockchain
- AUSD
- Stablecoin Issuance
---
