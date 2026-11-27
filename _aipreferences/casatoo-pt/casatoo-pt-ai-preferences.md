---
api_specs:
- filename: casatoo-pt-account-api-openapi.yml
  format: yaml
  label: Casatoo Account API
  slug: casatoo-pt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-account-api-openapi.yml
- filename: casatoo-pt-likes-api-openapi.yml
  format: yaml
  label: Casatoo Likes API
  slug: casatoo-pt-likes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-likes-api-openapi.yml
- filename: casatoo-pt-listings-api-openapi.yml
  format: yaml
  label: Casatoo Listings API
  slug: casatoo-pt-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-listings-api-openapi.yml
- filename: casatoo-pt-locations-api-openapi.yml
  format: yaml
  label: Casatoo Locations API
  slug: casatoo-pt-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-locations-api-openapi.yml
- filename: casatoo-pt-saved-searches-api-openapi.yml
  format: yaml
  label: Casatoo Saved searches API
  slug: casatoo-pt-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/casatoo-pt/openapi/casatoo-pt-saved-searches-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to scrape or extract data beyond normal usage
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
    llms_txt_url: https://casatoo.pt/llms.txt
    x-probed: https://casatoo.pt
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
name: Casatoo
provenance_date: '2026-11-09'
provider_name: Casatoo
provider_slug: casatoo-pt
slug: casatoo-pt-ai-preferences
source_date: '2026-11-09'
source_filename: casatoo-pt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://casatoo.pt/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Casatoo\naid: casatoo-pt\nurl: https://casatoo.pt/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to scrape or extract data beyond normal usage\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://casatoo.pt/llms.txt\n  x-probed: https://casatoo.pt\n"
source_yaml_url: https://artifacts.apis.io/casatoo-pt/ai-preferences/casatoo-pt-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Casatoo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- Property Search
- Portugal
- Price-Tracking
- Mortgage
- MCP
- AI Agents
---
