---
api_specs:
- filename: cipherowl-onchain-service-api-openapi.yml
  format: yaml
  label: CipherOwl Onchain Service API
  slug: cipherowl-onchain-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cipherowl/openapi/cipherowl-onchain-service-api-openapi.yml
- filename: cipherowl-private-data-api-api-openapi.yml
  format: yaml
  label: CipherOwl Private Data API
  slug: cipherowl-private-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cipherowl/openapi/cipherowl-private-data-api-api-openapi.yml
- filename: cipherowl-srr-api-api-openapi.yml
  format: yaml
  label: CipherOwl SRR API
  slug: cipherowl-srr-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cipherowl/openapi/cipherowl-srr-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use automated means to access the Services except through approved APIs or integrations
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
    llms_txt_url: https://cipherowl.com/llms.txt
    x-probed: https://cipherowl.ai
  train_ai:
    stance: conditional
    text: CipherOwl will not use Customer Data to train third-party foundation models unless expressly permitted by your organization’s agreement with CipherOwl or your organization’s written authorization.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CipherOwl
provenance_date: '2026-11-09'
provider_name: CipherOwl
provider_slug: cipherowl
slug: cipherowl-ai-preferences
source_date: '2026-11-09'
source_filename: cipherowl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cipherowl.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CipherOwl\naid: cipherowl\nurl: https://cipherowl.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: CipherOwl will not use Customer Data to train third-party foundation models unless expressly permitted by\n    your organization’s agreement with CipherOwl or your organization’s written authorization.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use automated means to access the Services except through approved APIs or integrations\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cipherowl.com/llms.txt\n  x-probed: https://cipherowl.ai\n"
source_yaml_url: https://artifacts.apis.io/cipherowl/ai-preferences/cipherowl-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CipherOwl's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Compliance
- Cryptocurrency
- Security
- Risk Management
- Sanctions Screening
- AML
- Digital Assets
- Stablecoins
- Web3
---
