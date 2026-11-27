---
api_specs:
- filename: simplybook-me-openapi-generated.yml
  format: yaml
  label: SimplyBook.me API
  slug: simplybook-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplybook-me/openapi/_ae-authored/simplybook-me-openapi-generated.yml
- filename: simplybook-me-admin-api-openapi.yml
  format: yaml
  label: SimplyBook.me Admin API
  slug: simplybook-me-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplybook-me/openapi/simplybook-me-admin-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to use any data mining, robots, or similar data gathering or extraction methods in connection with the System and the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Voice Booking is powered by OpenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://simplybook.me/llms.txt
    x-probed: https://simplybook.me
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
name: SimplyBook.me
provenance_date: '2026-11-10'
provider_name: SimplyBook.me
provider_slug: simplybook-me
slug: simplybook-me-ai-preferences
source_date: '2026-11-10'
source_filename: simplybook-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://simplybook.me/en/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SimplyBook.me\naid: simplybook-me\nurl: https://simplybook.me/en/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Voice Booking is powered by OpenAI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to use any data mining, robots, or similar data gathering or extraction methods in connection with the System\n    and the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://simplybook.me/llms.txt\n  x-probed: https://simplybook.me\n"
source_yaml_url: https://artifacts.apis.io/simplybook-me/ai-preferences/simplybook-me-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from SimplyBook.me's own page on 2026-11-10.
synthetic: false
tags:
- Scheduling
- Software-as-a-Service
- Booking
- Integration
- Automation
---
