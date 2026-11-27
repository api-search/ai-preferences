---
api_specs:
- filename: blockvision-monad-api-openapi.yml
  format: yaml
  label: BlockVision Monad API
  slug: blockvision-monad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockvision/openapi/blockvision-monad-api-openapi.yml
- filename: blockvision-sui-api-openapi.yml
  format: yaml
  label: BlockVision Sui API
  slug: blockvision-sui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockvision/openapi/blockvision-sui-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts to "scrape" data beyond the intended use of the provided APIs.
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
    x-probed: https://blockvision.org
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
name: BlockVision
provenance_date: '2026-11-09'
provider_name: BlockVision
provider_slug: blockvision
slug: blockvision-ai-preferences
source_date: '2026-11-09'
source_filename: blockvision-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blockvision.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BlockVision\naid: blockvision\nurl: https://blockvision.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts to \"scrape\" data beyond the intended use of the provided APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blockvision.org\n"
source_yaml_url: https://artifacts.apis.io/blockvision/ai-preferences/blockvision-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BlockVision's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Blockchain
- Web3
- Data Infrastructure
- Sui
- Monad
- NFT
- DeFi
- RPC Node
- Indexing
- Cryptocurrency
- Smart Contracts
---
