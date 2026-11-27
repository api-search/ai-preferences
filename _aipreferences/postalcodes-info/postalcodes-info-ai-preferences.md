---
api_specs:
- filename: postalcodes-info-downloads-api-openapi.yml
  format: yaml
  label: PostalCodes.info Downloads API
  slug: postalcodes-info-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-downloads-api-openapi.yml
- filename: postalcodes-info-lookup-pages-api-openapi.yml
  format: yaml
  label: PostalCodes.info Lookup Pages API
  slug: postalcodes-info-lookup-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-lookup-pages-api-openapi.yml
- filename: postalcodes-info-search-api-openapi.yml
  format: yaml
  label: PostalCodes.info Search API
  slug: postalcodes-info-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalcodes-info/openapi/postalcodes-info-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated retrieval must respect robots.txt and institutional headers.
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
    ai_txt_url: https://postalcodes.info/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://postalcodes.info/llms.txt
    x-probed: https://postalcodes.info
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
name: PostalCodes.info
provenance_date: '2026-11-10'
provider_name: PostalCodes.info
provider_slug: postalcodes-info
slug: postalcodes-info-ai-preferences
source_date: '2026-11-10'
source_filename: postalcodes-info-ai-preferences.yml
source_heading: AI Preferences
source_page: https://postalcodes.info/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PostalCodes.info\naid: postalcodes-info\nurl: https://postalcodes.info/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated retrieval must respect robots.txt and institutional headers.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://postalcodes.info/ai.txt\n  llms_txt_url: https://postalcodes.info/llms.txt\n\
  \  x-probed: https://postalcodes.info\n"
source_yaml_url: https://artifacts.apis.io/postalcodes-info/ai-preferences/postalcodes-info-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PostalCodes.info's own page on 2026-11-10.
synthetic: false
tags:
- Postal Codes
- Geocoding
- Open Data
- Address Validation
- Logistics
---
