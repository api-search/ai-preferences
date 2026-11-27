---
api_specs:
- filename: ankr-metrics-api-openapi.yml
  format: yaml
  label: ankr Metrics API
  slug: ankr-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-metrics-api-openapi.yml
- filename: ankr-nft-api-openapi.yml
  format: yaml
  label: ankr NFT API
  slug: ankr-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-nft-api-openapi.yml
- filename: ankr-query-api-openapi.yml
  format: yaml
  label: ankr Query API
  slug: ankr-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-query-api-openapi.yml
- filename: ankr-ratio-api-openapi.yml
  format: yaml
  label: ankr Ratio API
  slug: ankr-ratio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-ratio-api-openapi.yml
- filename: ankr-tasks-api-openapi.yml
  format: yaml
  label: ankr Tasks API
  slug: ankr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-tasks-api-openapi.yml
- filename: ankr-token-api-openapi.yml
  format: yaml
  label: ankr Token API
  slug: ankr-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-token-api-openapi.yml
- filename: ankr-validators-api-openapi.yml
  format: yaml
  label: ankr Validators API
  slug: ankr-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-validators-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots, scripts, or automation, to obtain Forge Points or Forge Drops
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
    llms_txt_url: https://www.ankr.com/llms.txt
    x-probed: https://www.ankr.com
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
name: Ankr
provenance_date: '2026-11-09'
provider_name: Ankr
provider_slug: ankr
slug: ankr-ai-preferences
source_date: '2026-11-09'
source_filename: ankr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ankr.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ankr\naid: ankr\nurl: https://www.ankr.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots, scripts, or automation, to obtain Forge Points or Forge Drops\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ankr.com/llms.txt\n  x-probed: https://www.ankr.com\n"
source_yaml_url: https://artifacts.apis.io/ankr/ai-preferences/ankr-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ankr's own page on 2026-11-09.
synthetic: false
tags:
- Web3
- EVM
- NFT
- Real-Time
- Ethereum
---
