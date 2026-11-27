---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: null
    x-probed: https://superhuman.com
  train_ai:
    stance: allowed
    text: your acceptance or rejection of our grammatical suggestions may help train our suggestion engine
  train_genai:
    stance: prohibited
    text: to develop foundation or large language models that compete with our Services
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Superhuman
provenance_date: '2026-11-10'
provider_name: Superhuman
provider_slug: superhuman
slug: superhuman-ai-preferences
source_date: '2026-11-10'
source_filename: superhuman-ai-preferences.yml
source_heading: AI Preferences
source_page: https://superhuman.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Superhuman\naid: superhuman\nurl: https://superhuman.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: your acceptance or rejection of our grammatical suggestions may help train our suggestion engine\ntrain_genai:\n  stance: prohibited\n  text: to develop foundation or large language models that compete with our Services\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://superhuman.com\n"
source_yaml_url: https://artifacts.apis.io/superhuman/ai-preferences/superhuman-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Superhuman's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Email
- Productivity
- Artificial Intelligence
- Email Client
- Documents
- MCP
- Agents
- Communications
---
