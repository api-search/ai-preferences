---
api_specs:
- filename: celestia-blob-api-openapi.yml
  format: yaml
  label: Celestia Node Blob API
  slug: celestia-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-blob-api-openapi.yml
- filename: celestia-contact-api-openapi.yml
  format: yaml
  label: Celestia Contact API
  slug: celestia-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-contact-api-openapi.yml
- filename: celestia-health-api-openapi.yml
  format: yaml
  label: Celestia Health API
  slug: celestia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-health-api-openapi.yml
- filename: celestia-subscribe-api-openapi.yml
  format: yaml
  label: Celestia Subscribe API
  slug: celestia-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celestia/openapi/celestia-subscribe-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software designed to modify the Services or impersonate a real-person
  agent_onboarding:
    stance: prohibited
    text: or mass-registering for accounts related to or provided by the Services
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://celestia.org/llms.txt
    x-probed: https://www.celestia.org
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
name: Celestia
provenance_date: '2026-11-09'
provider_name: Celestia
provider_slug: celestia
slug: celestia-ai-preferences
source_date: '2026-11-09'
source_filename: celestia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://celestia.org/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Celestia\naid: celestia\nurl: https://celestia.org/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: or mass-registering for accounts related to or provided by the Services\nagent_actions:\n  stance: prohibited\n  text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software\n    designed to modify the Services or impersonate a real-person\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://celestia.org/llms.txt\n  x-probed: https://www.celestia.org\n"
source_yaml_url: https://artifacts.apis.io/celestia/ai-preferences/celestia-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Celestia's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Data Availability
- Web3
- Infrastructure
- Open Source
- JSON-RPC
- Modular Blockchain
- Rollup
- Cryptography
- Developer Tools
---
