---
api_specs:
- filename: veradial-hooks-api-openapi.yml
  format: yaml
  label: VeraDial Hooks API
  slug: veradial-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-hooks-api-openapi.yml
- filename: veradial-keys-api-openapi.yml
  format: yaml
  label: VeraDial Keys API
  slug: veradial-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-keys-api-openapi.yml
- filename: veradial-lines-api-openapi.yml
  format: yaml
  label: VeraDial Lines API
  slug: veradial-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-lines-api-openapi.yml
- filename: veradial-me-api-openapi.yml
  format: yaml
  label: VeraDial Me API
  slug: veradial-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-me-api-openapi.yml
- filename: veradial-samples-api-openapi.yml
  format: yaml
  label: VeraDial Samples API
  slug: veradial-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veradial/openapi/veradial-samples-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Connecting VeraDial to an external auto-dialer, bot, or automated calling system.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: To draft a reply, the content of the message thread on that line — including images sent to you by MMS — is processed by a third-party AI provider (Google Gemini) while this feature is on.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://veradial.com/llms.txt
    x-probed: https://veradial.com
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
name: VeraDial
provenance_date: '2026-11-10'
provider_name: VeraDial
provider_slug: veradial
slug: veradial-ai-preferences
source_date: '2026-11-10'
source_filename: veradial-ai-preferences.yml
source_heading: AI Preferences
source_page: https://veradial.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VeraDial\naid: veradial\nurl: https://veradial.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To draft a reply, the content of the message thread on that line — including images sent to you by MMS —\n    is processed by a third-party AI provider (Google Gemini) while this feature is on.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Connecting VeraDial to an external auto-dialer, bot, or automated calling system.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://veradial.com/llms.txt\n  x-probed: https://veradial.com\n"
source_yaml_url: https://artifacts.apis.io/veradial/ai-preferences/veradial-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from VeraDial's own page on 2026-11-10.
synthetic: false
tags:
- AI Receptionist
- Business Phone
- Telephony
- Voice AI
- SMS
- Webhook
- MCP
- Small Business
---
