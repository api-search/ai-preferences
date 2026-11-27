---
api_specs:
- filename: engine-yard-openapi-generated.yml
  format: yaml
  label: Engine Yard API
  slug: engine-yard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/engine-yard/openapi/_ae-authored/engine-yard-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: unauthorized collection or use of personal or confidential information, including phishing, pharming, scamming, spidering, and harvesting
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
    x-probed: https://www.engineyard.com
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
name: Engine Yard
provenance_date: '2026-11-09'
provider_name: Engine Yard
provider_slug: engine-yard
slug: engine-yard-ai-preferences
source_date: '2026-11-09'
source_filename: engine-yard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.engineyard.com/policies/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Engine Yard\naid: engine-yard\nurl: https://www.engineyard.com/policies/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: unauthorized collection or use of personal or confidential information, including phishing, pharming, scamming,\n    spidering, and harvesting\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.engineyard.com\n"
source_yaml_url: https://artifacts.apis.io/engine-yard/ai-preferences/engine-yard-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Engine Yard's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Platform-as-a-Service
- Ruby
- Ruby on Rails
- Cloud Hosting
---
