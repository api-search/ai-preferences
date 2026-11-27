---
api_specs:
- filename: chartlink-app-account-api-openapi.yml
  format: yaml
  label: Chartlink Account API
  slug: chartlink-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-account-api-openapi.yml
- filename: chartlink-app-asset-types-api-openapi.yml
  format: yaml
  label: Chartlink Asset Types API
  slug: chartlink-app-asset-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-asset-types-api-openapi.yml
- filename: chartlink-app-assets-api-openapi.yml
  format: yaml
  label: Chartlink Assets API
  slug: chartlink-app-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-assets-api-openapi.yml
- filename: chartlink-app-billing-api-openapi.yml
  format: yaml
  label: Chartlink Billing API
  slug: chartlink-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-billing-api-openapi.yml
- filename: chartlink-app-billing-info-api-openapi.yml
  format: yaml
  label: Chartlink Billing Info API
  slug: chartlink-app-billing-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-billing-info-api-openapi.yml
- filename: chartlink-app-brands-api-openapi.yml
  format: yaml
  label: Chartlink Brands API
  slug: chartlink-app-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-brands-api-openapi.yml
- filename: chartlink-app-checkout-link-api-openapi.yml
  format: yaml
  label: Chartlink Checkout Link API
  slug: chartlink-app-checkout-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-checkout-link-api-openapi.yml
- filename: chartlink-app-data-api-openapi.yml
  format: yaml
  label: Chartlink Data API
  slug: chartlink-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-data-api-openapi.yml
- filename: chartlink-app-feedback-api-openapi.yml
  format: yaml
  label: Chartlink Feedback API
  slug: chartlink-app-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-feedback-api-openapi.yml
- filename: chartlink-app-fonts-api-openapi.yml
  format: yaml
  label: Chartlink Fonts API
  slug: chartlink-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-fonts-api-openapi.yml
- filename: chartlink-app-geographies-api-openapi.yml
  format: yaml
  label: Chartlink Geographies API
  slug: chartlink-app-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-geographies-api-openapi.yml
- filename: chartlink-app-invites-api-openapi.yml
  format: yaml
  label: Chartlink Invites API
  slug: chartlink-app-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-invites-api-openapi.yml
- filename: chartlink-app-keys-api-openapi.yml
  format: yaml
  label: Chartlink Keys API
  slug: chartlink-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-keys-api-openapi.yml
- filename: chartlink-app-oembed-api-openapi.yml
  format: yaml
  label: Chartlink Oembed API
  slug: chartlink-app-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-oembed-api-openapi.yml
- filename: chartlink-app-signup-api-openapi.yml
  format: yaml
  label: Chartlink Signup API
  slug: chartlink-app-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-signup-api-openapi.yml
- filename: chartlink-app-try-api-openapi.yml
  format: yaml
  label: Chartlink Try API
  slug: chartlink-app-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-try-api-openapi.yml
- filename: chartlink-app-whoami-api-openapi.yml
  format: yaml
  label: Chartlink Whoami API
  slug: chartlink-app-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-whoami-api-openapi.yml
- filename: chartlink-app-workspace-api-openapi.yml
  format: yaml
  label: Chartlink Workspace API
  slug: chartlink-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartlink-app/openapi/chartlink-app-workspace-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: API keys let your AI agents work in your workspace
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
    llms_txt_url: https://chartlink.app/llms.txt
    x-probed: https://chartlink.app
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
name: Chartlink
provenance_date: '2026-11-09'
provider_name: Chartlink
provider_slug: chartlink-app
slug: chartlink-app-ai-preferences
source_date: '2026-11-09'
source_filename: chartlink-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chartlink.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chartlink\naid: chartlink-app\nurl: https://chartlink.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: API keys let your AI agents work in your workspace\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chartlink.app/llms.txt\n  x-probed: https://chartlink.app\n"
source_yaml_url: https://artifacts.apis.io/chartlink-app/ai-preferences/chartlink-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chartlink's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Charts
- Branding
- Artificial Intelligence
- Marketing
- Visualization
---
