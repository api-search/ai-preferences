---
api_specs:
- filename: matik-oauth-postman-collection.json
  format: json
  label: Matik External API
  slug: matik-external-api
  spec_type: Postman
  url: https://artifacts.apis.io/matik/postman/matik-oauth-postman-collection.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any data mining, robots, or similar data gathering tools within the Services.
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
    llms_txt_url: https://www.matik.ai/llms.txt
    x-probed: https://matik.io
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
name: Matik
provenance_date: '2026-11-10'
provider_name: Matik
provider_slug: matik
slug: matik-ai-preferences
source_date: '2026-11-10'
source_filename: matik-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.matik.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Matik\naid: matik\nurl: https://www.matik.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any data mining, robots, or similar data gathering tools within the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.matik.ai/llms.txt\n  x-probed: https://matik.io\n"
source_yaml_url: https://artifacts.apis.io/matik/ai-preferences/matik-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Matik's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Content Automation
- Presentations
- Documents
- Data-Driven Content
- Sales Enablement
- Customer Success
- Revenue Operations
- Artificial Intelligence
- MCP
---
