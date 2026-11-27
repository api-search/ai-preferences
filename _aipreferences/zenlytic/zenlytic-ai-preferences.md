---
api_specs:
- filename: zenlytic-embedding-api-openapi.yml
  format: yaml
  label: Zenlytic Embedding API
  slug: zenlytic-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenlytic/openapi/zenlytic-embedding-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Your agents and contractors can access the Service, as well, so long as: (i) they are accessing it on your behalf, and (ii) you agree to be fully responsible for their behavior under this Agreement.'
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
    llms_txt_url: https://zenlytic.com/llms.txt
    x-probed: https://www.zenlytic.com
  train_ai:
    stance: prohibited
    text: Zenlytic will not use your Content to train any AI models (except for private AI models for your sole use), or to otherwise improve the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zenlytic
provenance_date: '2026-11-10'
provider_name: Zenlytic
provider_slug: zenlytic
slug: zenlytic-ai-preferences
source_date: '2026-11-10'
source_filename: zenlytic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.zenlytic.com/legal-and-support/legal/terms-of-service-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zenlytic\naid: zenlytic\nurl: https://docs.zenlytic.com/legal-and-support/legal/terms-of-service-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Zenlytic will not use your Content to train any AI models (except for private AI models for your sole use),\n    or to otherwise improve the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Your agents and contractors can access the Service, as well, so long as: (i) they are accessing\
  \ it on your\n    behalf, and (ii) you agree to be fully responsible for their behavior under this Agreement.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zenlytic.com/llms.txt\n  x-probed: https://www.zenlytic.com\n"
source_yaml_url: https://artifacts.apis.io/zenlytic/ai-preferences/zenlytic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Zenlytic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Commerce
- Business Intelligence
- Analytics
- Artificial Intelligence
- Data
- Embedded Analytics
- MCP
---
