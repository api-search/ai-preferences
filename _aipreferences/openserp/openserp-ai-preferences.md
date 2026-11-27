---
api_specs:
- filename: openserp-docs-api-openapi.yml
  format: yaml
  label: OpenSERP Docs API
  slug: openserp-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-docs-api-openapi.yml
- filename: openserp-health-api-openapi.yml
  format: yaml
  label: OpenSERP Health API
  slug: openserp-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-health-api-openapi.yml
- filename: openserp-mega-api-openapi.yml
  format: yaml
  label: OpenSERP Mega API
  slug: openserp-mega-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-mega-api-openapi.yml
- filename: openserp-search-api-openapi.yml
  format: yaml
  label: OpenSERP Search API
  slug: openserp-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-search-api-openapi.yml
- filename: openserp-stats-api-openapi.yml
  format: yaml
  label: OpenSERP Stats API
  slug: openserp-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openserp/openapi/openserp-stats-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to circumvent rate limits or security measures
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
    llms_txt_url: https://openserp.org/llms.txt
    x-probed: https://openserp.org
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
name: OpenSERP
provenance_date: '2026-11-10'
provider_name: OpenSERP
provider_slug: openserp
slug: openserp-ai-preferences
source_date: '2026-11-10'
source_filename: openserp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://openserp.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenSERP\naid: openserp\nurl: https://openserp.org/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to circumvent rate limits or security measures\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://openserp.org/llms.txt\n  x-probed: https://openserp.org\n"
source_yaml_url: https://artifacts.apis.io/openserp/ai-preferences/openserp-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from OpenSERP's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Search
- SERP
- Web Scraping
- Content Extraction
- AI Grounding
- Rank Tracking
- Open Source
- Developer Tools
---
