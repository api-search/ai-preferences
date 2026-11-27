---
api_specs:
- filename: placestack-com-account-api-openapi.yml
  format: yaml
  label: placestack-com Account API
  slug: placestack-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-account-api-openapi.yml
- filename: placestack-com-case-api-openapi.yml
  format: yaml
  label: placestack-com Case API
  slug: placestack-com-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-case-api-openapi.yml
- filename: placestack-com-event-api-openapi.yml
  format: yaml
  label: placestack-com Event API
  slug: placestack-com-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-event-api-openapi.yml
- filename: placestack-com-jurisdiction-api-openapi.yml
  format: yaml
  label: placestack-com Jurisdiction API
  slug: placestack-com-jurisdiction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-jurisdiction-api-openapi.yml
- filename: placestack-com-list-api-openapi.yml
  format: yaml
  label: placestack-com List API
  slug: placestack-com-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-list-api-openapi.yml
- filename: placestack-com-monitor-api-openapi.yml
  format: yaml
  label: placestack-com Monitor API
  slug: placestack-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-monitor-api-openapi.yml
- filename: placestack-com-parcel-api-openapi.yml
  format: yaml
  label: placestack-com Parcel API
  slug: placestack-com-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-parcel-api-openapi.yml
- filename: placestack-com-permit-api-openapi.yml
  format: yaml
  label: placestack-com Permit API
  slug: placestack-com-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-permit-api-openapi.yml
- filename: placestack-com-suggestion-api-openapi.yml
  format: yaml
  label: placestack-com Suggestion API
  slug: placestack-com-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-suggestion-api-openapi.yml
- filename: placestack-com-usage-api-openapi.yml
  format: yaml
  label: placestack-com Usage API
  slug: placestack-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-usage-api-openapi.yml
- filename: placestack-com-webhook-api-openapi.yml
  format: yaml
  label: placestack-com Webhook API
  slug: placestack-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-webhook-api-openapi.yml
- filename: placestack-com-zoning-api-openapi.yml
  format: yaml
  label: placestack-com Zoning API
  slug: placestack-com-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placestack-com/openapi/placestack-com-zoning-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Bulk download, scrape, cache or store the Data beyond what your application reasonably requires.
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
    llms_txt_url: https://placestack.com/llms.txt
    x-probed: https://placestack.com
  train_ai:
    stance: conditional
    text: Use the Data to train, fine-tune or improve an AI model that is offered to third parties, or in a way that lets an AI model reproduce a substantial portion of the Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: placestack-com
provenance_date: '2026-11-10'
provider_name: placestack-com
provider_slug: placestack-com
slug: placestack-com-ai-preferences
source_date: '2026-11-10'
source_filename: placestack-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://placestack.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: placestack-com\naid: placestack-com\nurl: https://placestack.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Data to train, fine-tune or improve an AI model that is offered to third parties, or in a way that\n    lets an AI model reproduce a substantial portion of the Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Bulk download, scrape, cache or store the Data beyond what your application reasonably requires.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://placestack.com/llms.txt\n  x-probed: https://placestack.com\n"
source_yaml_url: https://artifacts.apis.io/placestack-com/ai-preferences/placestack-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from placestack-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Real Estate
- Data
- Geospatial
- Property
---
