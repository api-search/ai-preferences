---
api_specs:
- filename: wetransform-openapi-generated.yml
  format: yaml
  label: WeTransform API
  slug: wetransform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/_ae-authored/wetransform-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not conduct any systematic or automated data collection activities (including, without limitation, scraping, data mining, data extraction and data harvesting) on or in relation to our website without our express written consent.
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
    llms_txt_url: null
    x-probed: https://wetransform.com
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
name: WeTransform
provenance_date: '2026-11-10'
provider_name: WeTransform
provider_slug: wetransform
slug: wetransform-ai-preferences
source_date: '2026-11-10'
source_filename: wetransform-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wetransform.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WeTransform\naid: wetransform\nurl: https://wetransform.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not conduct any systematic or automated data collection activities (including, without limitation,\n    scraping, data mining, data extraction and data harvesting) on or in relation to our website without our express\n    written consent.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://wetransform.com\n"
source_yaml_url: https://artifacts.apis.io/wetransform/ai-preferences/wetransform-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from WeTransform's own page on 2026-11-10.
synthetic: false
tags:
- Data Integration
- B2B SaaS
- No-Code
- Artificial Intelligence
- Embedded Import
---
