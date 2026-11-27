---
api_specs:
- filename: splitgate-matches-api-openapi.yml
  format: yaml
  label: Splitgate Matches API
  slug: splitgate-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splitgate/openapi/splitgate-matches-api-openapi.yml
- filename: splitgate-players-api-openapi.yml
  format: yaml
  label: Splitgate Players API
  slug: splitgate-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splitgate/openapi/splitgate-players-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.splitgate.com
  train_ai:
    stance: prohibited
    text: submit, process, or otherwise use Content to teach, train, fine-tune, or otherwise improve any artificial intelligence, machine learning models, algorithms, neural networks, natural language processing, deep learning, and/or any other system or technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Splitgate
provenance_date: '2026-11-10'
provider_name: Splitgate
provider_slug: splitgate
slug: splitgate-ai-preferences
source_date: '2026-11-10'
source_filename: splitgate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.splitgate.com/tos-eula/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Splitgate\naid: splitgate\nurl: https://www.splitgate.com/tos-eula/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: submit, process, or otherwise use Content to teach, train, fine-tune, or otherwise improve any artificial\n    intelligence, machine learning models, algorithms, neural networks, natural language processing, deep learning,\n    and/or any other system or technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.splitgate.com\n"
source_yaml_url: https://artifacts.apis.io/splitgate/ai-preferences/splitgate-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Splitgate's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Gaming
- Video Games
- Esports
- Player Statistics
- Leaderboards
- Match Data
- Entertainment
---
