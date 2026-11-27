---
api_specs:
- filename: crea-destination-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Destination API
  slug: crea-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-destination-api-openapi.yml
- filename: crea-lead-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Lead API
  slug: crea-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-lead-api-openapi.yml
- filename: crea-member-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Member API
  slug: crea-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-member-api-openapi.yml
- filename: crea-office-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Office API
  slug: crea-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-office-api-openapi.yml
- filename: crea-openhouse-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Open House API
  slug: crea-openhouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-openhouse-api-openapi.yml
- filename: crea-property-api-openapi.yml
  format: yaml
  label: CREA (REALTOR.ca) Property API
  slug: crea-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crea/openapi/crea-property-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Participants shall take reasonable precautions to prevent Scraping of their National Pool Websites and Member Websites, and to prevent the Listing Content from being displayed on any Website other than a National Pool Website or a Member Website.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.crea.ca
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
name: CREA (REALTOR.ca)
provenance_date: '2026-11-09'
provider_name: CREA (REALTOR.ca)
provider_slug: crea
slug: crea-ai-preferences
source_date: '2026-11-09'
source_filename: crea-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crea.ca/files/technology/english/DDFR-Policy-and-Rules-February-2024-ENG.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CREA (REALTOR.ca)\naid: crea\nurl: https://www.crea.ca/files/technology/english/DDFR-Policy-and-Rules-February-2024-ENG.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Participants shall take reasonable precautions to prevent Scraping of their National Pool Websites and Member\n    Websites, and to prevent the Listing Content from being displayed on any Website other than a National Pool\n \
  \   Website or a Member Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crea.ca\n"
source_yaml_url: https://artifacts.apis.io/crea/ai-preferences/crea-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CREA (REALTOR.ca)'s own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Canada
- Property Listings
- MLS
- IDX
- RESO
- OData
- Industry Body
- PropTech
- Data Syndication
---
