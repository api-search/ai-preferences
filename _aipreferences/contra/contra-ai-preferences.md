---
api_specs:
- filename: contra-public-api-api-openapi.yml
  format: yaml
  label: Contra Public Api
  slug: contra-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contra/openapi/contra-public-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to misuse Indy AI, including uploading false information, attempting to reverse engineer the platform, or using bots or scripts.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When using Indy AI, you confirm that Indy AI may access and process information from your profile, past projects, and platform communications.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://contra.com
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
name: Contra
provenance_date: '2026-11-09'
provider_name: Contra
provider_slug: contra
slug: contra-ai-preferences
source_date: '2026-11-09'
source_filename: contra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://contra.com/policies/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Contra\naid: contra\nurl: https://contra.com/policies/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When using Indy AI, you confirm that Indy AI may access and process information from your profile, past\n    projects, and platform communications.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to misuse Indy AI, including uploading false information, attempting to reverse engineer the\n    platform, or\
  \ using bots or scripts.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://contra.com\n"
source_yaml_url: https://artifacts.apis.io/contra/ai-preferences/contra-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Contra's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Future Of Work
- Freelance Marketplace
- Talent
- Hiring
- Professional Network
- MCP
- Developer API
---
