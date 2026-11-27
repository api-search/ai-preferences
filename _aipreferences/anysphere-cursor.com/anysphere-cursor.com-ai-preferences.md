---
api_specs:
- filename: anysphere-cursor.com-originservice-api-openapi.yml
  format: yaml
  label: Anysphere Cursor.com Origin Service API
  slug: anysphere-cursor.com-originservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere-cursor.com/openapi/anysphere-cursor.com-originservice-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) harvest, scrape, or extract data from the Service;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may use Content to provide the Service, comply with applicable law, enforce our terms and policies, and keep the Service safe.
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
    stance: conditional
    text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anysphere Cursor.com
provenance_date: '2026-11-09'
provider_name: Anysphere Cursor.com
provider_slug: anysphere-cursor.com
slug: anysphere-cursor.com-ai-preferences
source_date: '2026-11-09'
source_filename: anysphere-cursor.com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cursor.com/en-US/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anysphere Cursor.com\naid: anysphere-cursor.com\nurl: https://cursor.com/en-US/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE\n    EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.\ntrain_genai:\n  stance: conditional\n  text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE\n    EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.\nai_use:\n  stance: allowed\n  text: We may use Content\
  \ to provide the Service, comply with applicable law, enforce our terms and policies, and\n    keep the Service safe.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) harvest, scrape, or extract data from the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cursor.com/llms.txt\n  x-probed: https://cursor.com\n"
source_yaml_url: https://artifacts.apis.io/anysphere-cursor.com/ai-preferences/anysphere-cursor.com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Anysphere Cursor.com's own page on 2026-11-09.
synthetic: false
tags:
- AI Coding
- Development Tools
- Cloud Agents
- CLI
- Enterprise Software
---
