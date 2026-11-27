---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts, bots, or tools to access the Platform without written authorization
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: User queries and relevant legislative data are transmitted to third-party AI providers for processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://delilahusa.com/llms.txt
    x-probed: https://delilahusa.com
  train_ai:
    stance: prohibited
    text: You may NOT use AI-Generated Content to train, develop, or improve any competing artificial intelligence or machine learning model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Delilah
provenance_date: '2026-11-09'
provider_name: Delilah
provider_slug: delilahusa-com
slug: delilahusa-com-ai-preferences
source_date: '2026-11-09'
source_filename: delilahusa-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://delilahusa.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Delilah\naid: delilahusa-com\nurl: https://delilahusa.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may NOT use AI-Generated Content to train, develop, or improve any competing artificial intelligence\n    or machine learning model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: User queries and relevant legislative data are transmitted to third-party AI providers for processing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts, bots, or tools to access the Platform\
  \ without written authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://delilahusa.com/llms.txt\n  x-probed: https://delilahusa.com\n"
source_yaml_url: https://artifacts.apis.io/delilahusa-com/ai-preferences/delilahusa-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Delilah's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legislation
- Government
- Civic Technology
- Artificial Intelligence
- Policy
- MCP
- Public Data
---
