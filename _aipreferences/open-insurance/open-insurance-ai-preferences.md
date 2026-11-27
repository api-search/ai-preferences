---
api_specs:
- filename: open-insurance-policy-api-openapi.yml
  format: yaml
  label: Open Policy API
  slug: open-insurance-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-insurance/openapi/open-insurance-policy-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use of any type of data accumulation tool, robot, or spider to compile, disseminate, extract, process, reproduce, or repackage in any form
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
    x-probed: https://www.beopen.com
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
name: Open
provenance_date: '2026-11-10'
provider_name: Open
provider_slug: open-insurance
slug: open-insurance-ai-preferences
source_date: '2026-11-10'
source_filename: open-insurance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beopen.com/terms/australia
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Open\naid: open-insurance\nurl: https://beopen.com/terms/australia\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use of any type of data accumulation tool, robot, or spider to compile, disseminate, extract, process, reproduce,\n    or repackage in any form\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.beopen.com\n"
source_yaml_url: https://artifacts.apis.io/open-insurance/ai-preferences/open-insurance-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Open's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Australia
- Insurtech
- Embedded Insurance
- Property and Casualty
- Travel Insurance
- Underwriting
- Policy Administration
- White Label
- Quotes
---
