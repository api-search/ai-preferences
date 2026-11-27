---
api_specs:
- filename: blinkinbox-club-account-api-openapi.yml
  format: yaml
  label: blinkinbox-club Account API
  slug: blinkinbox-club-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkinbox-club/openapi/blinkinbox-club-account-api-openapi.yml
- filename: blinkinbox-club-domains-api-openapi.yml
  format: yaml
  label: blinkinbox-club Domains API
  slug: blinkinbox-club-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkinbox-club/openapi/blinkinbox-club-domains-api-openapi.yml
- filename: blinkinbox-club-inboxes-api-openapi.yml
  format: yaml
  label: blinkinbox-club Inboxes API
  slug: blinkinbox-club-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkinbox-club/openapi/blinkinbox-club-inboxes-api-openapi.yml
- filename: blinkinbox-club-messages-api-openapi.yml
  format: yaml
  label: blinkinbox-club Messages API
  slug: blinkinbox-club-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkinbox-club/openapi/blinkinbox-club-messages-api-openapi.yml
- filename: blinkinbox-club-webhooks-api-openapi.yml
  format: yaml
  label: blinkinbox-club Webhooks API
  slug: blinkinbox-club-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkinbox-club/openapi/blinkinbox-club-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you connect an AI agent or other automated tool, you are responsible for what it does with BlinkInbox, as if you had done it yourself.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Using BlinkInbox inside your own automated tests, products and AI agents is fine, as long as what they do follows these terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://blinkinbox.club/llms.txt
    x-probed: https://blinkinbox.club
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
name: blinkinbox-club
provenance_date: '2026-11-09'
provider_name: blinkinbox-club
provider_slug: blinkinbox-club
slug: blinkinbox-club-ai-preferences
source_date: '2026-11-09'
source_filename: blinkinbox-club-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blinkinbox.club/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: blinkinbox-club\naid: blinkinbox-club\nurl: https://blinkinbox.club/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Using BlinkInbox inside your own automated tests, products and AI agents is fine, as long as what they do\n    follows these terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you connect an AI agent or other automated tool, you are responsible for what it does with BlinkInbox,\n    as if you had done it yourself.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://blinkinbox.club/llms.txt\n  x-probed: https://blinkinbox.club\n"
source_yaml_url: https://artifacts.apis.io/blinkinbox-club/ai-preferences/blinkinbox-club-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from blinkinbox-club's own page on 2026-11-09.
synthetic: false
tags:
- Email
- MCP
- Developer Tools
- Disposable
---
