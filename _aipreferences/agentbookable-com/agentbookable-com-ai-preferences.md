---
api_specs:
- filename: agentbookable-com-availability-api-openapi.yml
  format: yaml
  label: Agentbookable Availability API
  slug: agentbookable-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-availability-api-openapi.yml
- filename: agentbookable-com-bookings-api-openapi.yml
  format: yaml
  label: Agentbookable Bookings API
  slug: agentbookable-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-bookings-api-openapi.yml
- filename: agentbookable-com-discovery-api-openapi.yml
  format: yaml
  label: Agentbookable Discovery API
  slug: agentbookable-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-discovery-api-openapi.yml
- filename: agentbookable-com-mandates-api-openapi.yml
  format: yaml
  label: Agentbookable Mandates API
  slug: agentbookable-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-mandates-api-openapi.yml
- filename: agentbookable-com-services-api-openapi.yml
  format: yaml
  label: Agentbookable Services API
  slug: agentbookable-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbookable-com/openapi/agentbookable-com-services-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must show the user the exact draft and obtain explicit affirmative consent before calling mandate/booking tools.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Consent binds to that draft. If the draft or slot changes (including SLOT_NO_LONGER_AVAILABLE), obtain fresh consent — never rebook unilaterally.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentbookable.com/llms.txt
    x-probed: https://agentbookable.com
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
name: Agentbookable
provenance_date: '2026-11-09'
provider_name: Agentbookable
provider_slug: agentbookable-com
slug: agentbookable-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentbookable-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentbookable.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentbookable\naid: agentbookable-com\nurl: https://agentbookable.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must show the user the exact draft and obtain explicit affirmative consent before calling mandate/booking\n    tools.\nagent_purchases:\n  stance: conditional\n  text: Consent binds to that draft. If the draft or slot changes (including SLOT_NO_LONGER_AVAILABLE), obtain\
  \ fresh\n    consent — never rebook unilaterally.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentbookable.com/llms.txt\n  x-probed: https://agentbookable.com\n"
source_yaml_url: https://artifacts.apis.io/agentbookable-com/ai-preferences/agentbookable-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Agentbookable's own page on 2026-11-09.
synthetic: false
tags:
- Booking
- Artificial Intelligence
- Scheduling
- Integration
- Automation
- Company
---
