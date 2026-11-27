---
api_specs:
- filename: accompany-openapi-generated.yml
  format: yaml
  label: Accompany API
  slug: accompany-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accompany/openapi/_ae-authored/accompany-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots or other automated methods to access the Services, add or download any of the data on Accompany;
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.accompany.com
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
name: Accompany
provenance_date: '2026-11-09'
provider_name: Accompany
provider_slug: accompany
slug: accompany-ai-preferences
source_date: '2026-11-09'
source_filename: accompany-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.accompany.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Accompany\naid: accompany\nurl: https://www.accompany.com/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots or other automated methods to access the Services, add or download any of the data on Accompany;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.accompany.com\n"
source_yaml_url: https://artifacts.apis.io/accompany/ai-preferences/accompany-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Accompany's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Relationship Intelligence
- Sales Intelligence
- Acquired
- Defunct
---
