---
api_specs:
- filename: maastricht-harvesting-api-openapi.yml
  format: yaml
  label: Maastricht University Harvesting API
  slug: maastricht-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maastricht/openapi/maastricht-harvesting-api-openapi.yml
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
    stance: conditional
    text: UM is committed to the ethical and responsible use of GenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.maastrichtuniversity.nl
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
name: Maastricht University
provenance_date: '2026-11-10'
provider_name: Maastricht University
provider_slug: maastricht
slug: maastricht-ai-preferences
source_date: '2026-11-10'
source_filename: maastricht-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.maastrichtuniversity.nl/news/policy-framework-generative-ai-officially-published
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Maastricht University\naid: maastricht\nurl: https://www.maastrichtuniversity.nl/news/policy-framework-generative-ai-officially-published\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: UM is committed to the ethical and responsible use of GenAI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.maastrichtuniversity.nl\n"
source_yaml_url: https://artifacts.apis.io/maastricht/ai-preferences/maastricht-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Maastricht University's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Netherlands
- Europe
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
- Open Access
- Public Research University
---
