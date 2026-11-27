---
api_specs:
- filename: handlediq-com-booking-status-api-openapi.yml
  format: yaml
  label: handlediq-com Booking Status API
  slug: handlediq-com-booking-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-booking-status-api-openapi.yml
- filename: handlediq-com-cancel-booking-api-openapi.yml
  format: yaml
  label: handlediq-com Cancel Booking API
  slug: handlediq-com-cancel-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-cancel-booking-api-openapi.yml
- filename: handlediq-com-find-help-api-openapi.yml
  format: yaml
  label: handlediq-com Find Help API
  slug: handlediq-com-find-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-find-help-api-openapi.yml
- filename: handlediq-com-get-quote-api-openapi.yml
  format: yaml
  label: handlediq-com Get Quote API
  slug: handlediq-com-get-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-get-quote-api-openapi.yml
- filename: handlediq-com-hold-time-api-openapi.yml
  format: yaml
  label: handlediq-com Hold Time API
  slug: handlediq-com-hold-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-hold-time-api-openapi.yml
- filename: handlediq-com-move-booking-api-openapi.yml
  format: yaml
  label: handlediq-com Move Booking API
  slug: handlediq-com-move-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-move-booking-api-openapi.yml
- filename: handlediq-com-request-service-api-openapi.yml
  format: yaml
  label: handlediq-com Request Service API
  slug: handlediq-com-request-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-request-service-api-openapi.yml
- filename: handlediq-com-verify-record-api-openapi.yml
  format: yaml
  label: handlediq-com Verify Record API
  slug: handlediq-com-verify-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/handlediq-com/openapi/handlediq-com-verify-record-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI in HandledIQ can read and suggest, but it never authorizes money moving or a message going out by itself; a person or a setting you chose does.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: AI in HandledIQ can read and suggest, but it never authorizes money moving or a message going out by itself; a person or a setting you chose does.
  ai_use:
    stance: conditional
    text: Show your customers’ names, phones, emails or streets to an AI app you connect, unless your shop’s owner turns that on for that app.
  signals:
    ai_txt_url: https://handlediq.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://handlediq.com/llms.txt
    x-probed: https://handlediq.com
  train_ai:
    stance: conditional
    text: A private model for your shop alone is made only if your shop’s owner says yes; it serves only your shop, and the owner can retire it at any time.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: handlediq-com
provenance_date: '2026-11-09'
provider_name: handlediq-com
provider_slug: handlediq-com
slug: handlediq-com-ai-preferences
source_date: '2026-11-09'
source_filename: handlediq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.handlediq.com/legal/terms.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: handlediq-com\naid: handlediq-com\nurl: https://app.handlediq.com/legal/terms.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: A private model for your shop alone is made only if your shop’s owner says yes; it serves only your shop,\n    and the owner can retire it at any time.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Show your customers’ names, phones, emails or streets to an AI app you connect, unless your shop’s owner\n    turns that on for that app.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: AI in HandledIQ can read and suggest, but it never authorizes money moving or a message going out by itself;\n    a person or a setting you chose does.\nagent_purchases:\n  stance: conditional\n  text: AI in HandledIQ can read and suggest, but it never authorizes money moving or a message going out by itself;\n    a person or a setting you chose does.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://handlediq.com/ai.txt\n  llms_txt_url: https://handlediq.com/llms.txt\n  x-probed: https://handlediq.com\n"
source_yaml_url: https://artifacts.apis.io/handlediq-com/ai-preferences/handlediq-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from handlediq-com's own page on 2026-11-09.
synthetic: false
tags:
- Field Service Management
- Software-as-a-Service
- Home Services
- Scheduling
- Payments
- Artificial Intelligence
---
