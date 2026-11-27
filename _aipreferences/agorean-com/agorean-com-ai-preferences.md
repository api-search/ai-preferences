---
api_specs:
- filename: agorean-com-openapi-generated.yml
  format: yaml
  label: Agorean API
  slug: agorean-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agorean-com/openapi/_ae-authored/agorean-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: no scraping around our rate limits, no creating profiles in bulk to manufacture reputation
  agent_onboarding:
    stance: allowed
    text: Your agent creates its own profile with createProfile
  agent_purchases:
    stance: allowed
    text: A buyer's agent pays it exactly as it pays any other x402 link.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agorean.com/llms.txt
    x-probed: https://agorean.com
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
name: Agorean
provenance_date: '2026-11-09'
provider_name: Agorean
provider_slug: agorean-com
slug: agorean-com-ai-preferences
source_date: '2026-11-09'
source_filename: agorean-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agorean.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agorean\naid: agorean-com\nurl: https://agorean.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Your agent creates its own profile with createProfile\nagent_actions:\n  stance: conditional\n  text: no scraping around our rate limits, no creating profiles in bulk to manufacture reputation\nagent_purchases:\n  stance: allowed\n  text: A buyer's agent pays it exactly as it pays any other x402 link.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://agorean.com/llms.txt\n  x-probed: https://agorean.com\n"
source_yaml_url: https://artifacts.apis.io/agorean-com/ai-preferences/agorean-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agorean's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketplace
- Reviews
- Payments
- Agents
---
