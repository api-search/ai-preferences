---
api_specs:
- filename: simple-ai-agents-api-openapi.yml
  format: yaml
  label: Simple AI Agents API
  slug: simple-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-agents-api-openapi.yml
- filename: simple-ai-call-notes-api-openapi.yml
  format: yaml
  label: Simple AI Call Notes API
  slug: simple-ai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-call-notes-api-openapi.yml
- filename: simple-ai-call-tags-api-openapi.yml
  format: yaml
  label: Simple AI Call Tags API
  slug: simple-ai-call-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-call-tags-api-openapi.yml
- filename: simple-ai-calls-api-openapi.yml
  format: yaml
  label: Simple AI Calls API
  slug: simple-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-calls-api-openapi.yml
- filename: simple-ai-contacts-api-openapi.yml
  format: yaml
  label: Simple AI Contacts API
  slug: simple-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-contacts-api-openapi.yml
- filename: simple-ai-custom-data-api-openapi.yml
  format: yaml
  label: Simple AI Custom Data API
  slug: simple-ai-custom-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-custom-data-api-openapi.yml
- filename: simple-ai-external-calls-api-openapi.yml
  format: yaml
  label: Simple AI External Calls API
  slug: simple-ai-external-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-external-calls-api-openapi.yml
- filename: simple-ai-feedback-api-openapi.yml
  format: yaml
  label: Simple AI Feedback API
  slug: simple-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-feedback-api-openapi.yml
- filename: simple-ai-interactions-api-openapi.yml
  format: yaml
  label: Simple AI Interactions API
  slug: simple-ai-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-interactions-api-openapi.yml
- filename: simple-ai-journeys-api-openapi.yml
  format: yaml
  label: Simple AI Journeys API
  slug: simple-ai-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-journeys-api-openapi.yml
- filename: simple-ai-numbers-api-openapi.yml
  format: yaml
  label: Simple AI Numbers API
  slug: simple-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-numbers-api-openapi.yml
- filename: simple-ai-voices-api-openapi.yml
  format: yaml
  label: Simple AI Voices API
  slug: simple-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-voices-api-openapi.yml
- filename: simple-ai-webhooks-api-openapi.yml
  format: yaml
  label: Simple AI Webhooks API
  slug: simple-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simple-ai/openapi/simple-ai-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: conduct, facilitate, authorize or permit any text or data mining, web scraping or indexing (whether manual or automatic) in relation to the Services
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
    x-probed: https://usesimple.ai
  train_ai:
    stance: prohibited
    text: conduct, facilitate, authorize or permit any text or data mining, web scraping or indexing (whether manual or automatic) in relation to the Services or any data, content, information or services provided via, or in relation to, the Services for any purpose, including the development, training or validation of artificial intelligence systems or models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Simple AI
provenance_date: '2026-11-10'
provider_name: Simple AI
provider_slug: simple-ai
slug: simple-ai-ai-preferences
source_date: '2026-11-10'
source_filename: simple-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usesimple.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Simple AI\naid: simple-ai\nurl: https://www.usesimple.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: conduct, facilitate, authorize or permit any text or data mining, web scraping or indexing (whether manual\n    or automatic) in relation to the Services or any data, content, information or services provided via, or in\n    relation to, the Services for any purpose, including the development, training or validation of artificial intelligence\n    systems or models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n \
  \ stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: conduct, facilitate, authorize or permit any text or data mining, web scraping or indexing (whether manual\n    or automatic) in relation to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://usesimple.ai\n"
source_yaml_url: https://artifacts.apis.io/simple-ai/ai-preferences/simple-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Simple AI's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Voice
- Telephony
- Software-as-a-Service
- Automation
- Contact Center
---
