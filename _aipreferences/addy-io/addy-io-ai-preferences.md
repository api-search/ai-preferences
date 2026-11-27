---
api_specs:
- filename: addy-io-account-details-api-openapi.yml
  format: yaml
  label: addy.io Account Details API
  slug: addy-io-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-account-details-api-openapi.yml
- filename: addy-io-account-notifications-api-openapi.yml
  format: yaml
  label: addy.io Account Notifications API
  slug: addy-io-account-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-account-notifications-api-openapi.yml
- filename: addy-io-alias-bulk-actions-api-openapi.yml
  format: yaml
  label: addy.io Alias Bulk Actions API
  slug: addy-io-alias-bulk-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-alias-bulk-actions-api-openapi.yml
- filename: addy-io-aliases-api-openapi.yml
  format: yaml
  label: addy.io Aliases API
  slug: addy-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-aliases-api-openapi.yml
- filename: addy-io-api-token-api-openapi.yml
  format: yaml
  label: addy.io API Token API
  slug: addy-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-api-token-api-openapi.yml
- filename: addy-io-app-version-api-openapi.yml
  format: yaml
  label: addy.io App Version API
  slug: addy-io-app-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-app-version-api-openapi.yml
- filename: addy-io-blocklist-api-openapi.yml
  format: yaml
  label: addy.io Blocklist API
  slug: addy-io-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-blocklist-api-openapi.yml
- filename: addy-io-domain-options-api-openapi.yml
  format: yaml
  label: addy.io Domain Options API
  slug: addy-io-domain-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-domain-options-api-openapi.yml
- filename: addy-io-domains-api-openapi.yml
  format: yaml
  label: addy.io Domains API
  slug: addy-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-domains-api-openapi.yml
- filename: addy-io-endpoints-api-openapi.yml
  format: yaml
  label: addy.io Endpoints API
  slug: addy-io-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-endpoints-api-openapi.yml
- filename: addy-io-failed-deliveries-api-openapi.yml
  format: yaml
  label: addy.io Failed Deliveries API
  slug: addy-io-failed-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-failed-deliveries-api-openapi.yml
- filename: addy-io-labels-api-openapi.yml
  format: yaml
  label: addy.io Labels API
  slug: addy-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-labels-api-openapi.yml
- filename: addy-io-recipients-api-openapi.yml
  format: yaml
  label: addy.io Recipients API
  slug: addy-io-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-recipients-api-openapi.yml
- filename: addy-io-rules-api-openapi.yml
  format: yaml
  label: addy.io Rules API
  slug: addy-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-rules-api-openapi.yml
- filename: addy-io-usernames-api-openapi.yml
  format: yaml
  label: addy.io Usernames API
  slug: addy-io-usernames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addy-io/openapi/addy-io-usernames-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or any automated methods are not authorised and will be terminated.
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
    x-probed: https://app.addy.io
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
name: addy.io
provenance_date: '2026-11-09'
provider_name: addy.io
provider_slug: addy-io
slug: addy-io-ai-preferences
source_date: '2026-11-09'
source_filename: addy-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://addy.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: addy.io\naid: addy-io\nurl: https://addy.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or any automated methods are not authorised and will be terminated.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://app.addy.io\n"
source_yaml_url: https://artifacts.apis.io/addy-io/ai-preferences/addy-io-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from addy.io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email
- Address
- Software-as-a-Service
- Web App
---
