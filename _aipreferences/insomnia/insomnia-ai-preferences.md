---
api_specs:
- filename: insomnia-mock-logs-api-openapi.yml
  format: yaml
  label: Insomnia Mock Logs API
  slug: insomnia-mock-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insomnia/openapi/insomnia-mock-logs-api-openapi.yml
- filename: insomnia-mock-routes-api-openapi.yml
  format: yaml
  label: Insomnia Mock Routes API
  slug: insomnia-mock-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insomnia/openapi/insomnia-mock-routes-api-openapi.yml
- filename: insomnia-mock-servers-api-openapi.yml
  format: yaml
  label: Insomnia Mock Servers API
  slug: insomnia-mock-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insomnia/openapi/insomnia-mock-servers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by automated methods are not permitted and will be deleted immediately without notice.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: Depending on your account plan, the Services may provide you the ability to develop tests for your API design specifications, as well as other functionality, using artificial intelligence tools.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://insomnia.rest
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
name: Insomnia
provenance_date: '2026-11-09'
provider_name: Insomnia
provider_slug: insomnia
slug: insomnia-ai-preferences
source_date: '2026-11-09'
source_filename: insomnia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://insomnia.rest/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Insomnia\naid: insomnia\nurl: https://insomnia.rest/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: Depending on your account plan, the Services may provide you the ability to develop tests for your API design\n    specifications, as well as other functionality, using artificial intelligence tools.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by automated methods are not permitted and will be deleted immediately without notice.\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://insomnia.rest\n"
source_yaml_url: https://artifacts.apis.io/insomnia/ai-preferences/insomnia-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Insomnia's own page on 2026-11-09.
synthetic: false
tags:
- API Design
- CLI
- Clients
- Developer Tools
- Mocking
- Platform
- Testing
- OpenAPI
---
