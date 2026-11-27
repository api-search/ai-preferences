---
api_specs:
- filename: dataddo-openapi-generated.yml
  format: yaml
  label: Dataddo API
  slug: dataddo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataddo/openapi/_ae-authored/dataddo-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree not to access (or attempt to access) any of the Services by any means other than through the interface that is provided by Dataddo, unless you have been specifically allowed to do so in a separate agreement with Dataddo.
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
    llms_txt_url: https://www.dataddo.com/llms.txt
    x-probed: https://www.dataddo.com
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
name: Dataddo
provenance_date: '2026-11-09'
provider_name: Dataddo
provider_slug: dataddo
slug: dataddo-ai-preferences
source_date: '2026-11-09'
source_filename: dataddo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dataddo.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dataddo\naid: dataddo\nurl: https://www.dataddo.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You agree not to access (or attempt to access) any of the Services by any means other than through the interface\n    that is provided by Dataddo, unless you have been specifically allowed to do so in a separate agreement with\n    Dataddo.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.dataddo.com/llms.txt\n  x-probed: https://www.dataddo.com\n"
source_yaml_url: https://artifacts.apis.io/dataddo/ai-preferences/dataddo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dataddo's own page on 2026-11-09.
synthetic: false
tags:
- Data Integration
- API Platform
- Artificial Intelligence
- Real-Time
- ETL
---
