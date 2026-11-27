---
api_specs:
- filename: pixepi-apps-api-openapi.yml
  format: yaml
  label: Pixepi Apps API
  slug: pixepi-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixepi/openapi/pixepi-apps-api-openapi.yml
- filename: pixepi-jobs-api-openapi.yml
  format: yaml
  label: Pixepi Jobs API
  slug: pixepi-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixepi/openapi/pixepi-jobs-api-openapi.yml
- filename: pixepi-usage-api-openapi.yml
  format: yaml
  label: Pixepi Usage API
  slug: pixepi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixepi/openapi/pixepi-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Automated attacks: unauthorised automated requests, scanning and attack attempts.'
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
    x-probed: https://pixepi.com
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
name: Pixepi
provenance_date: '2026-11-10'
provider_name: Pixepi
provider_slug: pixepi
slug: pixepi-ai-preferences
source_date: '2026-11-10'
source_filename: pixepi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pixepi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pixepi\naid: pixepi\nurl: https://pixepi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Automated attacks: unauthorised automated requests, scanning and attack attempts.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://pixepi.com\n"
source_yaml_url: https://artifacts.apis.io/pixepi/ai-preferences/pixepi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pixepi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Tools
- PDF
- Image
---
