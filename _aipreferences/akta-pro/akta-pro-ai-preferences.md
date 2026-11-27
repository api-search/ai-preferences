---
api_specs:
- filename: akta-pro-company-api-openapi.yml
  format: yaml
  label: akta.pro Company API
  slug: akta-pro-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-company-api-openapi.yml
- filename: akta-pro-list-generation-api-openapi.yml
  format: yaml
  label: akta.pro List Generation API
  slug: akta-pro-list-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-list-generation-api-openapi.yml
- filename: akta-pro-news-api-openapi.yml
  format: yaml
  label: akta.pro News API
  slug: akta-pro-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-news-api-openapi.yml
- filename: akta-pro-reviews-api-openapi.yml
  format: yaml
  label: akta.pro Reviews API
  slug: akta-pro-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-reviews-api-openapi.yml
- filename: akta-pro-supporting-apis-api-openapi.yml
  format: yaml
  label: akta.pro Supporting APIs API
  slug: akta-pro-supporting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akta-pro/openapi/akta-pro-supporting-apis-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the API through automated or non-human means other than as expressly permitted by the Documentation
  agent_onboarding:
    stance: prohibited
    text: Collect or use personal data obtained through the API for unauthorised purposes, including sending unsolicited communications or creating accounts by automated means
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
    llms_txt_url: https://akta.pro/llms.txt
    x-probed: https://akta.pro
  train_ai:
    stance: prohibited
    text: Use the API or its outputs to develop, train, or improve any competing AI, machine learning, or data intelligence product or service without our express prior written authorisation
  train_genai:
    stance: prohibited
    text: You may not use content returned by the API to train or fine-tune AI or machine learning models without our prior written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: akta.pro
provenance_date: '2026-11-09'
provider_name: akta.pro
provider_slug: akta-pro
slug: akta-pro-ai-preferences
source_date: '2026-11-09'
source_filename: akta-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://akta.pro/legal?tab=terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: akta.pro\naid: akta-pro\nurl: https://akta.pro/legal?tab=terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the API or its outputs to develop, train, or improve any competing AI, machine learning, or data intelligence\n    product or service without our express prior written authorisation\ntrain_genai:\n  stance: prohibited\n  text: You may not use content returned by the API to train or fine-tune AI or machine learning models without\n    our prior written consent\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Collect or use personal\
  \ data obtained through the API for unauthorised purposes, including sending unsolicited\n    communications or creating accounts by automated means\nagent_actions:\n  stance: prohibited\n  text: you will not access the API through automated or non-human means other than as expressly permitted by the\n    Documentation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://akta.pro/llms.txt\n  x-probed: https://akta.pro\n"
source_yaml_url: https://artifacts.apis.io/akta-pro/ai-preferences/akta-pro-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from akta.pro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Company Data
- Company Intelligence
- News
- Alternative Data
- Private Companies
- Firmographics
- Data Enrichment
- Signals
- MCP
- Market Intelligence
---
