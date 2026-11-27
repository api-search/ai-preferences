---
api_specs:
- filename: laka-accounts-api-openapi.yml
  format: yaml
  label: Laka Accounts API
  slug: laka-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-accounts-api-openapi.yml
- filename: laka-claims-api-openapi.yml
  format: yaml
  label: Laka Claims API
  slug: laka-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-claims-api-openapi.yml
- filename: laka-deeplinks-api-openapi.yml
  format: yaml
  label: Laka Deeplinks API
  slug: laka-deeplinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-deeplinks-api-openapi.yml
- filename: laka-fleets-api-openapi.yml
  format: yaml
  label: Laka Fleets API
  slug: laka-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-fleets-api-openapi.yml
- filename: laka-policies-api-openapi.yml
  format: yaml
  label: Laka Policies API
  slug: laka-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-policies-api-openapi.yml
- filename: laka-quote-api-openapi.yml
  format: yaml
  label: Laka Quote API
  slug: laka-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-quote-api-openapi.yml
- filename: laka-quotes-api-openapi.yml
  format: yaml
  label: Laka Quotes API
  slug: laka-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-quotes-api-openapi.yml
- filename: laka-reporting-api-openapi.yml
  format: yaml
  label: Laka Reporting API
  slug: laka-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-reporting-api-openapi.yml
- filename: laka-tasks-api-openapi.yml
  format: yaml
  label: Laka Tasks API
  slug: laka-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laka/openapi/laka-tasks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Sites
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Sites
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
    x-probed: https://laka.co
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
name: Laka
provenance_date: '2026-11-09'
provider_name: Laka
provider_slug: laka
slug: laka-ai-preferences
source_date: '2026-11-09'
source_filename: laka-ai-preferences.yml
source_heading: AI Preferences
source_page: https://laka.co/gb/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Laka\naid: laka\nurl: https://laka.co/gb/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Sites\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://laka.co\n"
source_yaml_url: https://artifacts.apis.io/laka/ai-preferences/laka-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Laka's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Cycling
- Micromobility
- Bicycle Insurance
- Claims
- Policies
- Quotes
- Embedded Insurance
- Europe
---
