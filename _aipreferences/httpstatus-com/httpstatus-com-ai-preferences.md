---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated use of the /api routes outside the website is not supported; use the MCP server or the public endpoints instead.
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://httpstatus.com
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
name: httpstatus-com
provenance_date: '2026-11-09'
provider_name: httpstatus-com
provider_slug: httpstatus-com
slug: httpstatus-com-ai-preferences
source_date: '2026-11-09'
source_filename: httpstatus-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://httpstatus.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: httpstatus-com\naid: httpstatus-com\nurl: https://httpstatus.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated use of the /api routes outside the website is not supported; use the MCP server or the public\n    endpoints instead.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://httpstatus.com\n"
source_yaml_url: https://artifacts.apis.io/httpstatus-com/ai-preferences/httpstatus-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from httpstatus-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- HTTP
- Status-Codes
- Developer Tools
- Open Source
---
