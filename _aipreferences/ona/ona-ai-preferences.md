---
api_specs:
- filename: ona-api-reference-openapi-generated.yml
  format: yaml
  label: Ona API Reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ona/openapi/_ae-authored/ona-api-reference-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any technology or other means not authorized by us to access our Sites or Site Materials, or to extract data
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
    llms_txt_url: https://ona.com/llms.txt
    x-probed: https://ona.com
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
name: Ona
provenance_date: '2026-11-10'
provider_name: Ona
provider_slug: ona
slug: ona-ai-preferences
source_date: '2026-11-10'
source_filename: ona-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ona.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ona\naid: ona\nurl: https://ona.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any technology or other means not authorized by us to access our Sites or Site Materials, or to extract\n    data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ona.com/llms.txt\n \
  \ x-probed: https://ona.com\n"
source_yaml_url: https://artifacts.apis.io/ona/ai-preferences/ona-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ona's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Cloud
- Development
- Platform
- Automation
---
