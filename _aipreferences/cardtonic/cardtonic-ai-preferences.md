---
api_specs:
- filename: cardtonic-auth-api-openapi.yml
  format: yaml
  label: Cardtonic Auth API
  slug: cardtonic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardtonic/openapi/cardtonic-auth-api-openapi.yml
- filename: cardtonic-user-api-openapi.yml
  format: yaml
  label: Cardtonic User API
  slug: cardtonic-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardtonic/openapi/cardtonic-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Carry out automated activities that consume an unreasonable amount of Cardtonic’s infrastructure.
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
    llms_txt_url: https://cardtonic.com/llms.txt
    x-probed: https://cardtonic.com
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
name: Cardtonic
provenance_date: '2026-11-09'
provider_name: Cardtonic
provider_slug: cardtonic
slug: cardtonic-ai-preferences
source_date: '2026-11-09'
source_filename: cardtonic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cardtonic.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cardtonic\naid: cardtonic\nurl: https://cardtonic.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Carry out automated activities that consume an unreasonable amount of Cardtonic’s infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cardtonic.com/llms.txt\n  x-probed:\
  \ https://cardtonic.com\n"
source_yaml_url: https://artifacts.apis.io/cardtonic/ai-preferences/cardtonic-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cardtonic's own page on 2026-11-09.
synthetic: false
tags:
- Africa
- Bill Payments
- eSIM
- Finance
- Fintech
- Gift Cards
- Ghana
- Nigeria
- Payments
- Virtual Dollar Cards
---
