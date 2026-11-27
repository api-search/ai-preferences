---
api_specs:
- filename: veritus-calls-api-openapi.yml
  format: yaml
  label: Veritus Calls API
  slug: veritus-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-calls-api-openapi.yml
- filename: veritus-clients-api-openapi.yml
  format: yaml
  label: Veritus Clients API
  slug: veritus-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-clients-api-openapi.yml
- filename: veritus-customers-api-openapi.yml
  format: yaml
  label: Veritus Customers API
  slug: veritus-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-customers-api-openapi.yml
- filename: veritus-interactions-api-openapi.yml
  format: yaml
  label: Veritus Interactions API
  slug: veritus-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-interactions-api-openapi.yml
- filename: veritus-veritus-api-api-openapi.yml
  format: yaml
  label: Veritus API
  slug: veritus-veritus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritus/openapi/veritus-veritus-api-api-openapi.yml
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://veritus.com
  train_ai:
    stance: prohibited
    text: use any Veritus Agent Content (as defined below) or the Customer Output for purposes of training, validation of, testing of, or any other development of, any artificial intelligence or other machine learning technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Veritus
provenance_date: '2026-11-10'
provider_name: Veritus
provider_slug: veritus
slug: veritus-ai-preferences
source_date: '2026-11-10'
source_filename: veritus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://veritus.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Veritus\naid: veritus\nurl: https://veritus.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any Veritus Agent Content (as defined below) or the Customer Output for purposes of training, validation\n    of, testing of, or any other development of, any artificial intelligence or other machine learning technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://veritus.com\n"
source_yaml_url: https://artifacts.apis.io/veritus/ai-preferences/veritus-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Veritus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Consumer Lending
- Collection
- AI Agents
- Voice AI
- Communications
- Compliance
- Debt Collection
---
