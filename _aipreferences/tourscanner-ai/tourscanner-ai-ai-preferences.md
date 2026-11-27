---
api_specs:
- filename: tourscanner-ai-tourscanner-api-openapi.yml
  format: yaml
  label: TourScanner API
  slug: tourscanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tourscanner-ai/openapi/tourscanner-ai-tourscanner-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You are responsible for all activity under your keys, including actions taken by your AI agents.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Tools that create checkouts, cancel or amend bookings act on real bookings unless we mark them as demo.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tourscanner.ai/llms.txt
    x-probed: https://tourscanner.ai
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
name: TourScanner AI
provenance_date: '2026-11-10'
provider_name: TourScanner AI
provider_slug: tourscanner-ai
slug: tourscanner-ai-ai-preferences
source_date: '2026-11-10'
source_filename: tourscanner-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tourscanner.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TourScanner AI\naid: tourscanner-ai\nurl: https://tourscanner.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You are responsible for all activity under your keys, including actions taken by your AI agents.\nagent_purchases:\n  stance: conditional\n  text: Tools that create checkouts, cancel or amend bookings act on real bookings unless we mark them as demo.\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tourscanner.ai/llms.txt\n  x-probed: https://tourscanner.ai\n"
source_yaml_url: https://artifacts.apis.io/tourscanner-ai/ai-preferences/tourscanner-ai-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from TourScanner AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Tours
- Activities
- Booking
---
