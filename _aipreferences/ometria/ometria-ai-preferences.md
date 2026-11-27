---
api_specs:
- filename: ometria-contacts-api-openapi.yml
  format: yaml
  label: Ometria Contacts API
  slug: ometria-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-contacts-api-openapi.yml
- filename: ometria-custom-event-api-openapi.yml
  format: yaml
  label: Ometria Custom Event API
  slug: ometria-custom-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-custom-event-api-openapi.yml
- filename: ometria-custom-fields-api-openapi.yml
  format: yaml
  label: Ometria Custom Fields API
  slug: ometria-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-custom-fields-api-openapi.yml
- filename: ometria-field-forget-email-phone-erasure-api-openapi.yml
  format: yaml
  label: Ometria Field forget (email / phone erasure) API
  slug: ometria-field-forget-email-phone-erasure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-field-forget-email-phone-erasure-api-openapi.yml
- filename: ometria-gdpr-anonymisation-requests-api-openapi.yml
  format: yaml
  label: Ometria GDPR anonymisation requests API
  slug: ometria-gdpr-anonymisation-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-gdpr-anonymisation-requests-api-openapi.yml
- filename: ometria-lists-api-openapi.yml
  format: yaml
  label: Ometria Lists API
  slug: ometria-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-lists-api-openapi.yml
- filename: ometria-orders-api-openapi.yml
  format: yaml
  label: Ometria Orders API
  slug: ometria-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-orders-api-openapi.yml
- filename: ometria-products-api-openapi.yml
  format: yaml
  label: Ometria Products API
  slug: ometria-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-products-api-openapi.yml
- filename: ometria-profiles-api-openapi.yml
  format: yaml
  label: Ometria Profiles API
  slug: ometria-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-profiles-api-openapi.yml
- filename: ometria-push-api-openapi.yml
  format: yaml
  label: Ometria Push API
  slug: ometria-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-push-api-openapi.yml
- filename: ometria-transactional-email-api-openapi.yml
  format: yaml
  label: Ometria Transactional Email API
  slug: ometria-transactional-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-transactional-email-api-openapi.yml
- filename: ometria-translation-requests-api-openapi.yml
  format: yaml
  label: Ometria Translation Requests API
  slug: ometria-translation-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-translation-requests-api-openapi.yml
- filename: ometria-unsubscribes-api-openapi.yml
  format: yaml
  label: Ometria Unsubscribes API
  slug: ometria-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ometria/openapi/ometria-unsubscribes-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated system, including without limitation “robots,” “spiders,” “offline readers,” to access the Ometria Service in a manner that sends more request messages to the Ometria Service than a human can reasonably produce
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
    x-probed: https://ometria.com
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
name: Ometria
provenance_date: '2026-11-10'
provider_name: Ometria
provider_slug: ometria
slug: ometria-ai-preferences
source_date: '2026-11-10'
source_filename: ometria-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ometria.com/terms-of-service-v7-1
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ometria\naid: ometria\nurl: https://ometria.com/terms-of-service-v7-1\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated system, including without limitation “robots,” “spiders,” “offline readers,” to access\n    the Ometria Service in a manner that sends more request messages to the Ometria Service than a human can reasonably\n    produce\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ometria.com\n"
source_yaml_url: https://artifacts.apis.io/ometria/ai-preferences/ometria-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ometria's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Retail
- Customer Data Platform
- Artificial Intelligence
- Marketing
---
