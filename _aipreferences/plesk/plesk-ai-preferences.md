---
api_specs:
- filename: plesk-openapi-generated.yml
  format: yaml
  label: Plesk API
  slug: plesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plesk/openapi/_ae-authored/plesk-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: in each case within the permissions available to the linked account and within the scope permitted by the applicable configuration
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You determine whether and to what extent the AI Features are made available to Your End Users
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.plesk.com/llms.txt
    x-probed: https://plesk.com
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
name: Plesk
provenance_date: '2026-11-10'
provider_name: Plesk
provider_slug: plesk
slug: plesk-ai-preferences
source_date: '2026-11-10'
source_filename: plesk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.plesk.com/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plesk\naid: plesk\nurl: https://www.plesk.com/legal/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You determine whether and to what extent the AI Features are made available to Your End Users\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: in each case within the permissions available to the linked account and within the scope permitted by the\n    applicable configuration\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.plesk.com/llms.txt\n  x-probed: https://plesk.com\n"
source_yaml_url: https://artifacts.apis.io/plesk/ai-preferences/plesk-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Plesk's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Web Hosting
- Server Management
- Control Panel
- Automation
- WordPress
---
