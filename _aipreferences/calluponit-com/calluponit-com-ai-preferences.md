---
api_specs:
- filename: calluponit-com-openapi-generated.yml
  format: yaml
  label: CallUpOnIt API
  slug: calluponit-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calluponit-com/openapi/_ae-authored/calluponit-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: A connected agent can read account and reminder information and create, edit, or cancel messages to your verified destinations within the permissions shown during connection.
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
    llms_txt_url: https://calluponit.com/llms.txt
    x-probed: https://calluponit.com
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
name: CallUpOnIt
provenance_date: '2026-11-09'
provider_name: CallUpOnIt
provider_slug: calluponit-com
slug: calluponit-com-ai-preferences
source_date: '2026-11-09'
source_filename: calluponit-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calluponit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CallUpOnIt\naid: calluponit-com\nurl: https://calluponit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: A connected agent can read account and reminder information and create, edit, or cancel messages to your\n    verified destinations within the permissions shown during connection.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://calluponit.com/llms.txt\n  x-probed: https://calluponit.com\n"
source_yaml_url: https://artifacts.apis.io/calluponit-com/ai-preferences/calluponit-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CallUpOnIt's own page on 2026-11-09.
synthetic: false
tags:
- Reminders
- voice-calls
- Email Scheduling
- AI Agents
---
