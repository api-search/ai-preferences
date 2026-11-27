---
api_specs:
- filename: avochato-avochato-api-api-openapi.yml
  format: yaml
  label: Avochato Avochato API
  slug: avochato-avochato-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-avochato-api-api-openapi.yml
- filename: avochato-broadcasts-api-openapi.yml
  format: yaml
  label: Avochato Broadcasts API
  slug: avochato-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-broadcasts-api-openapi.yml
- filename: avochato-campaigns-api-openapi.yml
  format: yaml
  label: Avochato Campaigns API
  slug: avochato-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-campaigns-api-openapi.yml
- filename: avochato-contacts-api-openapi.yml
  format: yaml
  label: Avochato Contacts API
  slug: avochato-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-contacts-api-openapi.yml
- filename: avochato-links-api-openapi.yml
  format: yaml
  label: Avochato Links API
  slug: avochato-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-links-api-openapi.yml
- filename: avochato-messages-api-openapi.yml
  format: yaml
  label: Avochato Messages API
  slug: avochato-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-messages-api-openapi.yml
- filename: avochato-tickets-api-openapi.yml
  format: yaml
  label: Avochato Tickets API
  slug: avochato-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-tickets-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Company Properties
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Company Properties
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
    llms_txt_url: https://www.avochato.com/llms.txt
    x-probed: https://www.avochato.com
  train_ai:
    stance: conditional
    text: for the purpose of providing the Services to you. Company may also exercise the foregoing license for the purpose of improving its products and services.
  train_genai:
    stance: conditional
    text: in any media now existing or hereafter developed (including, without limitation, electronic storage, machine learning, natural language processing, generative artificial intelligence)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Avochato
provenance_date: '2026-11-09'
provider_name: Avochato
provider_slug: avochato
slug: avochato-ai-preferences
source_date: '2026-11-09'
source_filename: avochato-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.avochato.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Avochato\naid: avochato\nurl: https://www.avochato.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: for the purpose of providing the Services to you. Company may also exercise the foregoing license for the\n    purpose of improving its products and services.\ntrain_genai:\n  stance: conditional\n  text: in any media now existing or hereafter developed (including, without limitation, electronic storage, machine\n    learning, natural language processing, generative artificial intelligence)\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance:\
  \ prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Company Properties\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Company\n    Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.avochato.com/llms.txt\n  x-probed: https://www.avochato.com\n"
source_yaml_url: https://artifacts.apis.io/avochato/ai-preferences/avochato-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Avochato's own page on 2026-11-09.
synthetic: false
tags:
- Messaging
- SMS
- RCS
- Voice
- Business
---
