---
api_specs:
- filename: anysphere-cursor-ai-originservice-api-openapi.yml
  format: yaml
  label: Anysphere Cursor Ai Origin Service API
  slug: anysphere-cursor-ai-originservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere-cursor-ai/openapi/anysphere-cursor-ai-originservice-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) harvest, scrape, or extract data from the Service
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
    llms_txt_url: https://cursor.com/llms.txt
    x-probed: https://cursor.com
  train_ai:
    stance: conditional
    text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anysphere Cursor Ai
provenance_date: '2026-11-09'
provider_name: Anysphere Cursor Ai
provider_slug: anysphere-cursor-ai
slug: anysphere-cursor-ai-ai-preferences
source_date: '2026-11-09'
source_filename: anysphere-cursor-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cursor.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anysphere Cursor Ai\naid: anysphere-cursor-ai\nurl: https://cursor.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE\n    EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) harvest, scrape, or extract data from the Service\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cursor.com/llms.txt\n  x-probed: https://cursor.com\n"
source_yaml_url: https://artifacts.apis.io/anysphere-cursor-ai/ai-preferences/anysphere-cursor-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Anysphere Cursor Ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Coding
- Developer Tools
- Automation
- Platform
---
