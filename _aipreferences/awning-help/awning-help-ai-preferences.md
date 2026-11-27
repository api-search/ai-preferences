---
api_specs:
- filename: awning-help-openapi-generated.yml
  format: yaml
  label: Awning API
  slug: awning-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awning-help/openapi/_ae-authored/awning-help-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: It must show you the details and ask you before making or cancelling a booking.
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
    llms_txt_url: https://awning.help/llms.txt
    x-probed: https://awning.help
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
name: Awning
provenance_date: '2026-11-09'
provider_name: Awning
provider_slug: awning-help
slug: awning-help-ai-preferences
source_date: '2026-11-09'
source_filename: awning-help-ai-preferences.yml
source_heading: AI Preferences
source_page: https://awning.help/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Awning\naid: awning-help\nurl: https://awning.help/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: It must show you the details and ask you before making or cancelling a booking.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://awning.help/llms.txt\n  x-probed: https://awning.help\n"
source_yaml_url: https://artifacts.apis.io/awning-help/ai-preferences/awning-help-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Awning's own page on 2026-11-09.
synthetic: false
tags:
- Booking
- Local Services
- AI Assistant
- Marketplace
- Scheduling
---
