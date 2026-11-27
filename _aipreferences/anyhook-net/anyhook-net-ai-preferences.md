---
api_specs:
- filename: anyhook-net-anyhook-api-api-openapi.yml
  format: yaml
  label: AnyHook AnyHook API
  slug: anyhook-net-anyhook-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-anyhook-api-api-openapi.yml
- filename: anyhook-net-api-keys-api-openapi.yml
  format: yaml
  label: AnyHook Api Keys API
  slug: anyhook-net-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-api-keys-api-openapi.yml
- filename: anyhook-net-apps-api-openapi.yml
  format: yaml
  label: AnyHook Apps API
  slug: anyhook-net-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-apps-api-openapi.yml
- filename: anyhook-net-claim-api-openapi.yml
  format: yaml
  label: AnyHook Claim API
  slug: anyhook-net-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-claim-api-openapi.yml
- filename: anyhook-net-connect-api-openapi.yml
  format: yaml
  label: AnyHook Connect API
  slug: anyhook-net-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-connect-api-openapi.yml
- filename: anyhook-net-events-api-openapi.yml
  format: yaml
  label: AnyHook Events API
  slug: anyhook-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-events-api-openapi.yml
- filename: anyhook-net-quickstart-api-openapi.yml
  format: yaml
  label: AnyHook Quickstart API
  slug: anyhook-net-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-quickstart-api-openapi.yml
- filename: anyhook-net-usage-api-openapi.yml
  format: yaml
  label: AnyHook Usage API
  slug: anyhook-net-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anyhook-net/openapi/anyhook-net-usage-api-openapi.yml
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
    llms_txt_url: https://anyhook.net/llms.txt
    x-probed: https://anyhook.net
  train_ai:
    stance: prohibited
    text: We do not use your payload data to train machine learning models or build advertising profiles.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AnyHook
provenance_date: '2026-11-09'
provider_name: AnyHook
provider_slug: anyhook-net
slug: anyhook-net-ai-preferences
source_date: '2026-11-09'
source_filename: anyhook-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anyhook.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnyHook\naid: anyhook-net\nurl: https://anyhook.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your payload data to train machine learning models or build advertising profiles.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anyhook.net/llms.txt\n  x-probed: https://anyhook.net\n"
source_yaml_url: https://artifacts.apis.io/anyhook-net/ai-preferences/anyhook-net-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from AnyHook's own page on 2026-11-09.
synthetic: false
tags:
- Webhook
- Integration
- Reliability
- Developer Tools
- event-replay
---
