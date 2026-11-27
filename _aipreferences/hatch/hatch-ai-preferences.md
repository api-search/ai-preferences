---
api_specs:
- filename: hatch-contacts-api-openapi.yml
  format: yaml
  label: Hatch Contacts API
  slug: hatch-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hatch/openapi/hatch-contacts-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: Customer and its Authorized Users may upload content for processing by the Platform and receive corresponding outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.usehatchapp.com/llms.txt
    x-probed: https://www.usehatchapp.com
  train_ai:
    stance: conditional
    text: Customer grants Hatch a non-exclusive license to host, copy, process, and transmit the Customer Data solely to provide and improve the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hatch
provenance_date: '2026-11-09'
provider_name: Hatch
provider_slug: hatch
slug: hatch-ai-preferences
source_date: '2026-11-09'
source_filename: hatch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usehatchapp.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hatch\naid: hatch\nurl: https://www.usehatchapp.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer grants Hatch a non-exclusive license to host, copy, process, and transmit the Customer Data solely\n    to provide and improve the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer and its Authorized Users may upload content for processing by the Platform and receive corresponding\n    outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.usehatchapp.com/llms.txt\n  x-probed: https://www.usehatchapp.com\n"
source_yaml_url: https://artifacts.apis.io/hatch/ai-preferences/hatch-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Hatch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Vertical Software
- Customer Communication
- Conversational AI
- SMS
- Voice
- Email
- Marketing
- Home Services
- Contact Center
---
