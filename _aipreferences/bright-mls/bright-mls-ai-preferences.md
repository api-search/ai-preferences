---
api_specs:
- filename: bright-mls-auth-api-openapi.yml
  format: yaml
  label: Bright MLS Auth API
  slug: bright-mls-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-auth-api-openapi.yml
- filename: bright-mls-listing-api-openapi.yml
  format: yaml
  label: Bright MLS Listing API
  slug: bright-mls-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-listing-api-openapi.yml
- filename: bright-mls-manifests-api-openapi.yml
  format: yaml
  label: Bright MLS Manifests API
  slug: bright-mls-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-manifests-api-openapi.yml
- filename: bright-mls-user-api-openapi.yml
  format: yaml
  label: Bright MLS User API
  slug: bright-mls-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-user-api-openapi.yml
- filename: bright-mls-data-hub-api-openapi.yml
  format: yaml
  label: Bright MLS Data Hub API
  slug: bright-mls-data-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-data-hub-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any robot, spider, crawler, scraper, interface, scripts, or other automated means to collect information or otherwise interact with the Site;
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
    llms_txt_url: https://www.brightmls.com/llms.txt
    x-probed: https://www.brightmls.com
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
name: Bright MLS
provenance_date: '2026-11-09'
provider_name: Bright MLS
provider_slug: bright-mls
slug: bright-mls-ai-preferences
source_date: '2026-11-09'
source_filename: bright-mls-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brightmls.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bright MLS\naid: bright-mls\nurl: https://www.brightmls.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using any robot, spider, crawler, scraper, interface, scripts, or other automated means to collect information\n    or otherwise interact with the Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.brightmls.com/llms.txt\n  x-probed: https://www.brightmls.com\n"
source_yaml_url: https://artifacts.apis.io/bright-mls/ai-preferences/bright-mls-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bright MLS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- MLS
- RESO
- OData
- Listings
- Property Data
---
