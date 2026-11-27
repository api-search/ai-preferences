---
api_specs:
- filename: trato-contracts-api-openapi.yml
  format: yaml
  label: Trato Contracts API
  slug: trato-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-contracts-api-openapi.yml
- filename: trato-custom-properties-api-openapi.yml
  format: yaml
  label: Trato Custom Properties API
  slug: trato-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-custom-properties-api-openapi.yml
- filename: trato-participants-api-openapi.yml
  format: yaml
  label: Trato Participants API
  slug: trato-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-participants-api-openapi.yml
- filename: trato-spectators-api-openapi.yml
  format: yaml
  label: Trato Spectators API
  slug: trato-spectators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-spectators-api-openapi.yml
- filename: trato-templates-api-openapi.yml
  format: yaml
  label: Trato Templates API
  slug: trato-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trato/openapi/trato-templates-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use robots, spiders, scrapers or other automated means to access the Services without our express written consent.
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
    x-probed: https://trato.io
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
name: Trato
provenance_date: '2026-11-10'
provider_name: Trato
provider_slug: trato
slug: trato-ai-preferences
source_date: '2026-11-10'
source_filename: trato-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trato.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trato\naid: trato\nurl: https://trato.io/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use robots, spiders, scrapers or other automated means to access the Services without our express written\n    consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://trato.io\n"
source_yaml_url: https://artifacts.apis.io/trato/ai-preferences/trato-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Trato's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Contract Management
- Contract Lifecycle Management
- E-Signature
- Legal Tech
- Document Management
- Workflow Automation
- Legal
---
