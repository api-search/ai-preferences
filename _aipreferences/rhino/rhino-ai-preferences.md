---
api_specs:
- filename: rhino-authentication-api-openapi.yml
  format: yaml
  label: Rhino Authentication API
  slug: rhino-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-authentication-api-openapi.yml
- filename: rhino-partnerapi-v2-test-resident-api-openapi.yml
  format: yaml
  label: Rhino Partner Api::V2::Test::Resident API
  slug: rhino-partnerapi-v2-test-resident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-partnerapi-v2-test-resident-api-openapi.yml
- filename: rhino-partnerapi-v2-test-sayrhinouser-api-openapi.yml
  format: yaml
  label: Rhino Partner Api::V2::Test::Sayrhino User API
  slug: rhino-partnerapi-v2-test-sayrhinouser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-partnerapi-v2-test-sayrhinouser-api-openapi.yml
- filename: rhino-prospects-api-openapi.yml
  format: yaml
  label: Rhino Prospects API
  slug: rhino-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-prospects-api-openapi.yml
- filename: rhino-webhooks-api-openapi.yml
  format: yaml
  label: Rhino Webhooks API
  slug: rhino-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rhino/openapi/rhino-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use or launch any automated system, including without limitation, "robots", "spiders," or "offline readers," that accesses the Website or Services in a manner that sends more request messages to the related servers in a given period of time than a human can reasonably produce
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
    x-probed: https://www.sayrhino.com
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
name: Rhino
provenance_date: '2026-11-10'
provider_name: Rhino
provider_slug: rhino
slug: rhino-ai-preferences
source_date: '2026-11-10'
source_filename: rhino-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.greenlightrent.com/terms_of_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rhino\naid: rhino\nurl: https://www.greenlightrent.com/terms_of_service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use or launch any automated system, including without limitation, \"robots\", \"spiders,\"\n    or \"offline readers,\" that accesses the Website or Services in a manner that sends more request messages to\n    the related servers in a given period of time than\
  \ a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sayrhino.com\n"
source_yaml_url: https://artifacts.apis.io/rhino/ai-preferences/rhino-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Rhino's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Insurtech
- Real Estate
- Property Management
- Rentals
- Security Deposits
- Renters Insurance
- Webhook
- Partner API
---
