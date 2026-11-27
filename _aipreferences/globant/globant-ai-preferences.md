---
api_specs:
- filename: globant-catalog-api-openapi.yml
  format: yaml
  label: Globant Catalog API
  slug: globant-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globant/openapi/globant-catalog-api-openapi.yml
- filename: globant-health-api-openapi.yml
  format: yaml
  label: Globant Health API
  slug: globant-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globant/openapi/globant-health-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Every action the Services take in your Google account is initiated by you, or by an agent acting on your instructions within the Services; we never act in your Google account on our own initiative.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Your requests are processed by one or more of the AI models available in your workspace.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.globant.com
  train_ai:
    stance: prohibited
    text: Globant never uses it to develop, improve or train generalized or non-personalized artificial intelligence or machine learning models.
  train_genai:
    stance: conditional
    text: the providers of the AI models described under “Artificial intelligence” below, which operate under enterprise agreements with Globant that prohibit using your data to train or improve their models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Globant
provenance_date: '2026-11-09'
provider_name: Globant
provider_slug: globant
slug: globant-ai-preferences
source_date: '2026-11-09'
source_filename: globant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glob.ai/en/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Globant\naid: globant\nurl: https://glob.ai/en/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Globant never uses it to develop, improve or train generalized or non-personalized artificial intelligence\n    or machine learning models.\ntrain_genai:\n  stance: conditional\n  text: the providers of the AI models described under “Artificial intelligence” below, which operate under enterprise\n    agreements with Globant that prohibit using your data to train or improve their models\nai_use:\n  stance: allowed\n  text: Your requests are processed by one or more of the AI models available\
  \ in your workspace.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Every action the Services take in your Google account is initiated by you, or by an agent acting on your\n    instructions within the Services; we never act in your Google account on our own initiative.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.globant.com\n"
source_yaml_url: https://artifacts.apis.io/globant/ai-preferences/globant-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Globant's own page on 2026-11-09.
synthetic: false
tags:
- Software
- Digital Transformation
- Artificial Intelligence
- Agents
- MCP
- Consulting
- Enterprise
---
