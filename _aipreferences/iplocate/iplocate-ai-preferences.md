---
api_specs:
- filename: iplocate-openapi.yml
  format: yaml
  label: IPLocate API
  slug: iplocate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iplocate/openapi/iplocate-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or other automated methods are not permitted.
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
    llms_txt_url: https://www.iplocate.io/llms.txt
    x-probed: https://www.iplocate.io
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
name: IPLocate (formerly GeoIPs)
provenance_date: '2026-11-09'
provider_name: IPLocate (formerly GeoIPs)
provider_slug: iplocate
slug: iplocate-ai-preferences
source_date: '2026-11-09'
source_filename: iplocate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.iplocate.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: IPLocate (formerly GeoIPs)\naid: iplocate\nurl: https://www.iplocate.io/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.iplocate.io/llms.txt\n  x-probed:\
  \ https://www.iplocate.io\n"
source_yaml_url: https://artifacts.apis.io/iplocate/ai-preferences/iplocate-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from IPLocate (formerly GeoIPs)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- IP Geolocation
- Threat Detection
- Privacy
- Data
---
