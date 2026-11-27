---
api_specs:
- filename: vooma-carriers-api-openapi.yml
  format: yaml
  label: Vooma Carriers API
  slug: vooma-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-carriers-api-openapi.yml
- filename: vooma-contacts-api-openapi.yml
  format: yaml
  label: Vooma Contacts API
  slug: vooma-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-contacts-api-openapi.yml
- filename: vooma-customers-api-openapi.yml
  format: yaml
  label: Vooma Customers API
  slug: vooma-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-customers-api-openapi.yml
- filename: vooma-locations-api-openapi.yml
  format: yaml
  label: Vooma Locations API
  slug: vooma-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-locations-api-openapi.yml
- filename: vooma-movements-api-openapi.yml
  format: yaml
  label: Vooma Movements API
  slug: vooma-movements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-movements-api-openapi.yml
- filename: vooma-quotes-api-openapi.yml
  format: yaml
  label: Vooma Quotes API
  slug: vooma-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-quotes-api-openapi.yml
- filename: vooma-shipments-api-openapi.yml
  format: yaml
  label: Vooma Shipments API
  slug: vooma-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-shipments-api-openapi.yml
- filename: vooma-tracking-status-api-openapi.yml
  format: yaml
  label: Vooma Tracking Status API
  slug: vooma-tracking-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-tracking-status-api-openapi.yml
- filename: vooma-webhooks-api-openapi.yml
  format: yaml
  label: Vooma Webhooks API
  slug: vooma-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-webhooks-api-openapi.yml
- filename: vooma-api-api-openapi.yml
  format: yaml
  label: Vooma API
  slug: vooma-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooma/openapi/vooma-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://www.vooma.com/llms.txt
    x-probed: https://www.vooma.com
  train_ai:
    stance: conditional
    text: (b) use Subscriber Data on an aggregated and anonymized basis to improve the Vooma Service; provided, that, the license grant in subpart (b) shall be perpetual and irrevocable.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vooma
provenance_date: '2026-11-10'
provider_name: Vooma
provider_slug: vooma
slug: vooma-ai-preferences
source_date: '2026-11-10'
source_filename: vooma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vooma.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vooma\naid: vooma\nurl: https://www.vooma.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (b) use Subscriber Data on an aggregated and anonymized basis to improve the Vooma Service; provided, that,\n    the license grant in subpart (b) shall be perpetual and irrevocable.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.vooma.com/llms.txt\n  x-probed: https://www.vooma.com\n"
source_yaml_url: https://artifacts.apis.io/vooma/ai-preferences/vooma-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Vooma's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Freight
- Logistics
- Transportation
- TMS
- Agents
- Freight Brokerage
---
