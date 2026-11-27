---
api_specs:
- filename: beeper-accounts-api-openapi.yml
  format: yaml
  label: Beeper Accounts API
  slug: beeper-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-accounts-api-openapi.yml
- filename: beeper-app-api-openapi.yml
  format: yaml
  label: Beeper App API
  slug: beeper-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-app-api-openapi.yml
- filename: beeper-chats-api-openapi.yml
  format: yaml
  label: Beeper Chats API
  slug: beeper-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-chats-api-openapi.yml
- filename: beeper-contacts-api-openapi.yml
  format: yaml
  label: Beeper Contacts API
  slug: beeper-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-contacts-api-openapi.yml
- filename: beeper-files-api-openapi.yml
  format: yaml
  label: Beeper Files API
  slug: beeper-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-files-api-openapi.yml
- filename: beeper-messages-api-openapi.yml
  format: yaml
  label: Beeper Messages API
  slug: beeper-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-messages-api-openapi.yml
- filename: beeper-server-api-openapi.yml
  format: yaml
  label: Beeper Server API
  slug: beeper-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beeper/openapi/beeper-server-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You also may not (i) use any robot, spider, scraper, deep link, or other similar automated data gathering or extraction tools, programs, algorithms or methodology to access, acquire, copy or monitor Beeper or any portion of Beeper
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
    llms_txt_url: https://www.beeper.com/llms.txt
    x-probed: https://beeper.com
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
name: Beeper
provenance_date: '2026-11-09'
provider_name: Beeper
provider_slug: beeper
slug: beeper-ai-preferences
source_date: '2026-11-09'
source_filename: beeper-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beeper.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beeper\naid: beeper\nurl: https://www.beeper.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You also may not (i) use any robot, spider, scraper, deep link, or other similar automated data gathering\n    or extraction tools, programs, algorithms or methodology to access, acquire, copy or monitor Beeper or any portion\n    of Beeper\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.beeper.com/llms.txt\n  x-probed: https://beeper.com\n"
source_yaml_url: https://artifacts.apis.io/beeper/ai-preferences/beeper-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Beeper's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Messaging
- Chat
- Communications
- Matrix
- MCP
- Desktop
- Aggregator
- Real-Time
---
