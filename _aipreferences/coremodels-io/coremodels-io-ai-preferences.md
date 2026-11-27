---
api_specs:
- filename: coremodels-io-integrationapi-api-openapi.yml
  format: yaml
  label: coremodels-io Integration API
  slug: coremodels-io-integrationapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coremodels-io/openapi/coremodels-io-integrationapi-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Automated access is allowed and expected through the MCP endpoint and API within the rate limits shown on the pricing page.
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
    content_signals: true
    llms_txt_url: https://www.coremodels.io/llms.txt
    x-probed: https://coremodels.io
  train_ai:
    stance: prohibited
    text: We do not sell Customer Data, and we do not use Customer Data to train machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: coremodels-io
provenance_date: '2026-11-09'
provider_name: coremodels-io
provider_slug: coremodels-io
slug: coremodels-io-ai-preferences
source_date: '2026-11-09'
source_filename: coremodels-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coremodels.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: coremodels-io\naid: coremodels-io\nurl: https://www.coremodels.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell Customer Data, and we do not use Customer Data to train machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Automated access is allowed and expected through the MCP endpoint and API within the rate limits shown on\n    the pricing page.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.coremodels.io/llms.txt\n  x-probed: https://coremodels.io\n"
source_yaml_url: https://artifacts.apis.io/coremodels-io/ai-preferences/coremodels-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from coremodels-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Modeling
- API Platform
- Integration
- Schema-Mapping
---
