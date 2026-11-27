---
api_specs:
- filename: emerson-electric-device-summary-api-openapi.yml
  format: yaml
  label: Emerson Electric Device Summary API
  slug: emerson-electric-device-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerson-electric/openapi/emerson-electric-device-summary-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or launch any type of automated system, including but not limited to, "robots," "spiders," or "offline readers," etc., that accesses our Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You agree not to submit any personal information, confidential data, or restricted information to AI Products.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.emerson.com
  train_ai:
    stance: conditional
    text: AI Providers may use data you share with an AI Product in accordance with their terms and policies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Emerson Electric
provenance_date: '2026-11-09'
provider_name: Emerson Electric
provider_slug: emerson-electric
slug: emerson-electric-ai-preferences
source_date: '2026-11-09'
source_filename: emerson-electric-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.emerson.com/en/corporate/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Emerson Electric\naid: emerson-electric\nurl: https://www.emerson.com/en/corporate/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: AI Providers may use data you share with an AI Product in accordance with their terms and policies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You agree not to submit any personal information, confidential data, or restricted information to AI Products.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or launch any type of automated system, including\
  \ but not limited to, \"robots,\" \"spiders,\" or \"offline\n    readers,\" etc., that accesses our Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.emerson.com\n"
source_yaml_url: https://artifacts.apis.io/emerson-electric/ai-preferences/emerson-electric-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Emerson Electric's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 500
- Automation
- Industrial
- Process Control
- Measurement Instrumentation
- Devices
---
