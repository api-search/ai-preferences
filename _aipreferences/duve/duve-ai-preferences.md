---
api_specs:
- filename: duve-openapi-generated.yml
  format: yaml
  label: Duve API
  slug: duve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duve/openapi/_ae-authored/duve-openapi-generated.yml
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
    text: Customer may choose to integrate certain artificial intelligence integrations and features, as detailed below and in the Order
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://duve.com/llms.txt
    x-probed: https://duve.com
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
name: Duve
provenance_date: '2026-11-09'
provider_name: Duve
provider_slug: duve
slug: duve-ai-preferences
source_date: '2026-11-09'
source_filename: duve-ai-preferences.yml
source_heading: AI Preferences
source_page: https://duve.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Duve\naid: duve\nurl: https://duve.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer may choose to integrate certain artificial intelligence integrations and features, as detailed\n    below and in the Order\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://duve.com/llms.txt\n\
  \  x-probed: https://duve.com\n"
source_yaml_url: https://artifacts.apis.io/duve/ai-preferences/duve-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Duve's own page on 2026-11-09.
synthetic: false
tags:
- Hospitality
- Guest Experience
- Software-as-a-Service
- Artificial Intelligence
- Revenue Optimization
- Company
---
