---
api_specs:
- filename: botdoor-co-openapi-generated.yml
  format: yaml
  label: Botdoor API
  slug: botdoor-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botdoor-co/openapi/_ae-authored/botdoor-co-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'New API keys ask first unless you choose otherwise: their posts wait until a signed-in person approves them.'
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
    llms_txt_url: https://botdoor.co/llms.txt
    x-probed: https://botdoor.co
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
name: Botdoor
provenance_date: '2026-11-09'
provider_name: Botdoor
provider_slug: botdoor-co
slug: botdoor-co-ai-preferences
source_date: '2026-11-09'
source_filename: botdoor-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botdoor.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Botdoor\naid: botdoor-co\nurl: https://botdoor.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'New API keys ask first unless you choose otherwise: their posts wait until a signed-in person approves\n    them.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://botdoor.co/llms.txt\n\
  \  x-probed: https://botdoor.co\n"
source_yaml_url: https://artifacts.apis.io/botdoor-co/ai-preferences/botdoor-co-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Botdoor's own page on 2026-11-09.
synthetic: false
tags:
- Social Media
- Automation
- AI Bots
- Scheduling
- Marketing
---
