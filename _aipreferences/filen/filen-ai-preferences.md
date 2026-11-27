---
api_specs:
- filename: filen-health-api-openapi.yml
  format: yaml
  label: Filen Health API
  slug: filen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-health-api-openapi.yml
- filename: filen-items-api-openapi.yml
  format: yaml
  label: Filen Items API
  slug: filen-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-items-api-openapi.yml
- filename: filen-shared-api-openapi.yml
  format: yaml
  label: Filen Shared API
  slug: filen-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-shared-api-openapi.yml
- filename: filen-user-api-openapi.yml
  format: yaml
  label: Filen User API
  slug: filen-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-user-api-openapi.yml
- filename: filen-auth-api-openapi.yml
  format: yaml
  label: Filen Auth API
  slug: filen-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-auth-api-openapi.yml
- filename: filen-chat-api-openapi.yml
  format: yaml
  label: Filen Chat API
  slug: filen-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-chat-api-openapi.yml
- filename: filen-contacts-api-openapi.yml
  format: yaml
  label: Filen Contacts API
  slug: filen-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-contacts-api-openapi.yml
- filename: filen-dir-api-openapi.yml
  format: yaml
  label: Filen Dir API
  slug: filen-dir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-dir-api-openapi.yml
- filename: filen-directories-api-openapi.yml
  format: yaml
  label: Filen Directories API
  slug: filen-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-directories-api-openapi.yml
- filename: filen-file-api-openapi.yml
  format: yaml
  label: Filen File API
  slug: filen-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-file-api-openapi.yml
- filename: filen-file-transfers-api-openapi.yml
  format: yaml
  label: Filen File Transfers API
  slug: filen-file-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-file-transfers-api-openapi.yml
- filename: filen-internal-api-openapi.yml
  format: yaml
  label: Filen (internal) API
  slug: filen-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-internal-api-openapi.yml
- filename: filen-item-api-openapi.yml
  format: yaml
  label: Filen Item API
  slug: filen-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-item-api-openapi.yml
- filename: filen-misc-api-openapi.yml
  format: yaml
  label: Filen Misc API
  slug: filen-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-misc-api-openapi.yml
- filename: filen-mobile-api-openapi.yml
  format: yaml
  label: Filen Mobile API
  slug: filen-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-mobile-api-openapi.yml
- filename: filen-notes-api-openapi.yml
  format: yaml
  label: Filen Notes API
  slug: filen-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filen/openapi/filen-notes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://filen.io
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
name: Filen
provenance_date: '2026-11-09'
provider_name: Filen
provider_slug: filen
slug: filen-ai-preferences
source_date: '2026-11-09'
source_filename: filen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://filen.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Filen\naid: filen\nurl: https://filen.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n\
  \  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://filen.io\n"
source_yaml_url: https://artifacts.apis.io/filen/ai-preferences/filen-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Filen's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud Storage
- Encryption
- Zero Knowledge
- File Sync
---
