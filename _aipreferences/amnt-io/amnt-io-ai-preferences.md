---
api_specs:
- filename: amnt-io-account-api-openapi.yml
  format: yaml
  label: AMNT Account API
  slug: amnt-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amnt-io/openapi/amnt-io-account-api-openapi.yml
- filename: amnt-io-agents-api-openapi.yml
  format: yaml
  label: AMNT Agents API
  slug: amnt-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amnt-io/openapi/amnt-io-agents-api-openapi.yml
- filename: amnt-io-runs-api-openapi.yml
  format: yaml
  label: AMNT Runs API
  slug: amnt-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amnt-io/openapi/amnt-io-runs-api-openapi.yml
- filename: amnt-io-svg-api-openapi.yml
  format: yaml
  label: AMNT SVG API
  slug: amnt-io-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amnt-io/openapi/amnt-io-svg-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: copy, scrape or access the Services by automated means, except through the interfaces we provide for that purpose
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
    llms_txt_url: https://amnt.io/llms.txt
    x-probed: https://amnt.io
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
name: AMNT
provenance_date: '2026-11-09'
provider_name: AMNT
provider_slug: amnt-io
slug: amnt-io-ai-preferences
source_date: '2026-11-09'
source_filename: amnt-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amnt.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AMNT\naid: amnt-io\nurl: https://amnt.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: copy, scrape or access the Services by automated means, except through the interfaces we provide for that\n    purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amnt.io/llms.txt\n  x-probed:\
  \ https://amnt.io\n"
source_yaml_url: https://artifacts.apis.io/amnt-io/ai-preferences/amnt-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AMNT's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Tools
- Creators
- Developers
- Agents
---
