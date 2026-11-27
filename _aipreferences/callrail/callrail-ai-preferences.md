---
api_specs:
- filename: callrail-accounts-api-openapi.yml
  format: yaml
  label: CallRail Accounts API
  slug: callrail-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callrail/openapi/callrail-accounts-api-openapi.yml
- filename: callrail-calls-api-openapi.yml
  format: yaml
  label: CallRail Calls API
  slug: callrail-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callrail/openapi/callrail-calls-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, or other automated or manual means to access a Service, or copy any content or information from any Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: CallRail provides artificial intelligence (“AI”) through certain of its Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.callrail.com
  train_ai:
    stance: conditional
    text: CallRail does not involve the use of personal health information or financial information to train its AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CallRail
provenance_date: '2026-11-09'
provider_name: CallRail
provider_slug: callrail
slug: callrail-ai-preferences
source_date: '2026-11-09'
source_filename: callrail-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.callrail.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CallRail\naid: callrail\nurl: https://www.callrail.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: CallRail does not involve the use of personal health information or financial information to train its AI\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: CallRail provides artificial intelligence (“AI”) through certain of its Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, or other automated or manual means to access a\
  \ Service, or copy any content\n    or information from any Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.callrail.com\n"
source_yaml_url: https://artifacts.apis.io/callrail/ai-preferences/callrail-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from CallRail's own page on 2026-11-09.
synthetic: false
tags:
- Call Tracking
- Conversation Intelligence
- Marketing Attribution
- Lead Tracking
- Telephony
- Analytics
- Form Tracking
- Attribution
---
