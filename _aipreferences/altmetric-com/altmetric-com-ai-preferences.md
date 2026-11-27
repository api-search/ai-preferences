---
api_specs:
- filename: altmetric-com-openapi-generated.yml
  format: yaml
  label: Altmetric API
  slug: altmetric-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altmetric-com/openapi/_ae-authored/altmetric-com-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, or other processes to
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: nor use in connection with any search functionality, or to otherwise power any products / apps / tools / systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.altmetric.com
  train_ai:
    stance: prohibited
    text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial intelligence-related methods or technologies.
  train_genai:
    stance: prohibited
    text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial intelligence-related methods or technologies.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Altmetric
provenance_date: '2026-11-09'
provider_name: Altmetric
provider_slug: altmetric-com
slug: altmetric-com-ai-preferences
source_date: '2026-11-09'
source_filename: altmetric-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.altmetric.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Altmetric\naid: altmetric-com\nurl: https://www.altmetric.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial\n    intelligence-related methods or technologies.\ntrain_genai:\n  stance: prohibited\n  text: or as (or to create) an input for or otherwise in connection with machine learning, model training or artificial\n    intelligence-related methods or technologies.\nai_use:\n  stance: prohibited\n  text: nor use in connection with any search functionality, or\
  \ to otherwise power any products / apps / tools /\n    systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, or other processes to\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.altmetric.com\n"
source_yaml_url: https://artifacts.apis.io/altmetric-com/ai-preferences/altmetric-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Altmetric's own page on 2026-11-09.
synthetic: false
tags:
- Research
- Metrics
- Analytics
- Scholarly Communication
- Altmetrics
---
