---
api_specs:
- filename: dimensions-authentication-api-openapi.yml
  format: yaml
  label: Dimensions Authentication API
  slug: dimensions-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensions/openapi/dimensions-authentication-api-openapi.yml
- filename: dimensions-query-api-openapi.yml
  format: yaml
  label: Dimensions Query API
  slug: dimensions-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensions/openapi/dimensions-query-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated means, including robots, scripts, or spiders to access, monitor, crawl, scrape, spider or mine
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: use in connection with any search functionality, or to otherwise power any products / apps / tools / systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.dimensions.ai
  train_ai:
    stance: conditional
    text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial intelligence-related methods or technologies, except as expressly authorized by us in advance in writing on a case-by-case basis
  train_genai:
    stance: conditional
    text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial intelligence-related methods or technologies, except as expressly authorized by us in advance in writing on a case-by-case basis
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dimensions
provenance_date: '2026-11-09'
provider_name: Dimensions
provider_slug: dimensions
slug: dimensions-ai-preferences
source_date: '2026-11-09'
source_filename: dimensions-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dimensions.ai/website-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dimensions\naid: dimensions\nurl: https://www.dimensions.ai/website-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial\n    intelligence-related methods or technologies, except as expressly authorized by us in advance in writing on\n    a case-by-case basis\ntrain_genai:\n  stance: conditional\n  text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial\n    intelligence-related methods or technologies, except\
  \ as expressly authorized by us in advance in writing on\n    a case-by-case basis\nai_use:\n  stance: prohibited\n  text: use in connection with any search functionality, or to otherwise power any products / apps / tools / systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated means, including robots, scripts, or spiders to access, monitor, crawl, scrape,\n    spider or mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dimensions.ai\n"
source_yaml_url: https://artifacts.apis.io/dimensions/ai-preferences/dimensions-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Dimensions's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- Research
- Publications
- Grants
- Patents
- Clinical Trials
- Jupyter Notebooks
- Scientometrics
- Bibliometrics
- Research Intelligence
- Datasets
- Policy Documents
- MCP
- Research Data
---
