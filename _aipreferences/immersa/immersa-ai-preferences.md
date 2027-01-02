---
api_specs:
- filename: immersa-openapi-generated.yml
  format: yaml
  label: Immersa API
  slug: immersa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immersa/openapi/_ae-authored/immersa-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access the Service by any means other than through the interface that is provided by Immersa for use in accessing the Service.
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
    llms_txt_url: https://www.marcopolo.dev/llms.txt
    x-probed: https://www.marcopolo.dev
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
name: Immersa
provenance_date: '2026-11-09'
provider_name: Immersa
provider_slug: immersa
slug: immersa-ai-preferences
source_date: '2026-11-09'
source_filename: immersa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.marcopolo.dev/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Immersa\naid: immersa\nurl: https://www.marcopolo.dev/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access the Service by any means other than through the interface that is provided by Immersa\n    for use in accessing the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.marcopolo.dev/llms.txt\n  x-probed: https://www.marcopolo.dev\n"
source_yaml_url: https://artifacts.apis.io/immersa/ai-preferences/immersa-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Immersa's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data Gateway
- Platform
- Security
---
