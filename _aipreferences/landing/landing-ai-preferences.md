---
api_specs:
- filename: landing-public-api-openapi.yml
  format: yaml
  label: Landing Public API
  slug: landing-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landing/openapi/landing-public-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use spiders, robots, data mining techniques or other automated devices or programs to catalog, download or otherwise reproduce, store or distribute any information or content available on the Site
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
    content_signals: true
    llms_txt_url: https://www.hellolanding.com/llms.txt
    x-probed: https://www.hellolanding.com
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
name: Landing
provenance_date: '2026-11-09'
provider_name: Landing
provider_slug: landing
slug: landing-ai-preferences
source_date: '2026-11-09'
source_filename: landing-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hellolanding.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Landing\naid: landing\nurl: https://www.hellolanding.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use spiders, robots, data mining techniques or other automated devices or programs to catalog, download\n    or otherwise reproduce, store or distribute any information or content available on the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.hellolanding.com/llms.txt\n  x-probed: https://www.hellolanding.com\n"
source_yaml_url: https://artifacts.apis.io/landing/ai-preferences/landing-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Landing's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PropTech
- Real Estate
- Rentals
- Furnished Apartments
- Corporate Housing
- Travel
- Agent-Native
- MCP
- Search
---
