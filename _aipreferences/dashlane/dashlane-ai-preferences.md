---
api_specs:
- filename: dashlane-teams-api-openapi.yml
  format: yaml
  label: Dashlane Teams API
  slug: dashlane-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dashlane/openapi/dashlane-teams-api-openapi.yml
- filename: dashlane-time-api-openapi.yml
  format: yaml
  label: Dashlane Time API
  slug: dashlane-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dashlane/openapi/dashlane-time-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automatic or manual process to harvest information from the Site or Services, except that commercial search engines may use spiders to copy materials from the Site solely as necessary to create publicly available searchable indices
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
    llms_txt_url: https://www.dashlane.com/llms.txt
    x-probed: https://www.dashlane.com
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
name: Dashlane
provenance_date: '2026-11-09'
provider_name: Dashlane
provider_slug: dashlane
slug: dashlane-ai-preferences
source_date: '2026-11-09'
source_filename: dashlane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dashlane.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dashlane\naid: dashlane\nurl: https://www.dashlane.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automatic or manual process to harvest information from the Site or Services, except that commercial\n    search engines may use spiders to copy materials from the Site solely as necessary to create publicly available\n    searchable indices\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.dashlane.com/llms.txt\n  x-probed: https://www.dashlane.com\n"
source_yaml_url: https://artifacts.apis.io/dashlane/ai-preferences/dashlane-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dashlane's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Password Management
- Identity
- Security
- Credential Monitoring
- Secrets Management
---
