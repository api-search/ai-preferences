---
api_specs:
- filename: noerrands-com-booking-api-openapi.yml
  format: yaml
  label: noerrands-com Booking API
  slug: noerrands-com-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-booking-api-openapi.yml
- filename: noerrands-com-cards-api-openapi.yml
  format: yaml
  label: noerrands-com Cards API
  slug: noerrands-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-cards-api-openapi.yml
- filename: noerrands-com-fax-api-openapi.yml
  format: yaml
  label: noerrands-com Fax API
  slug: noerrands-com-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-fax-api-openapi.yml
- filename: noerrands-com-mail-api-openapi.yml
  format: yaml
  label: noerrands-com Mail API
  slug: noerrands-com-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-mail-api-openapi.yml
- filename: noerrands-com-prints-api-openapi.yml
  format: yaml
  label: noerrands-com Prints API
  slug: noerrands-com-prints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-prints-api-openapi.yml
- filename: noerrands-com-ship-api-openapi.yml
  format: yaml
  label: noerrands-com Ship API
  slug: noerrands-com-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-ship-api-openapi.yml
- filename: noerrands-com-sign-api-openapi.yml
  format: yaml
  label: noerrands-com Sign API
  slug: noerrands-com-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-sign-api-openapi.yml
- filename: noerrands-com-tables-api-openapi.yml
  format: yaml
  label: noerrands-com Tables API
  slug: noerrands-com-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noerrands-com/openapi/noerrands-com-tables-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Our connector brief requires the agent to get your explicit approval before any action that costs money or sends something.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Our connector brief requires the agent to get your explicit approval before any action that costs money or sends something.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://noerrands.com/llms.txt
    x-probed: https://noerrands.com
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
name: noerrands-com
provenance_date: '2026-11-10'
provider_name: noerrands-com
provider_slug: noerrands-com
slug: noerrands-com-ai-preferences
source_date: '2026-11-10'
source_filename: noerrands-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://noerrands.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: noerrands-com\naid: noerrands-com\nurl: https://noerrands.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Our connector brief requires the agent to get your explicit approval before any action that costs money\n    or sends something.\nagent_purchases:\n  stance: conditional\n  text: Our connector brief requires the agent to get your explicit approval before any action that costs money\n\
  \    or sends something.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://noerrands.com/llms.txt\n  x-probed: https://noerrands.com\n"
source_yaml_url: https://artifacts.apis.io/noerrands-com/ai-preferences/noerrands-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from noerrands-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Productivity
- Messaging
---
