---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Send abusive, fraudulent, or illegal volume to third-party sites (mass scraping, credential stuffing, fake account creation, denial of service).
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
    llms_txt_url: https://rindler.ai/llms.txt
    x-probed: https://rindler.ai
  train_ai:
    stance: prohibited
    text: We do not use your content to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rindler
provenance_date: '2026-11-10'
provider_name: Rindler
provider_slug: rindler
slug: rindler-ai-preferences
source_date: '2026-11-10'
source_filename: rindler-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rindler.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rindler\naid: rindler\nurl: https://rindler.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Send abusive, fraudulent, or illegal volume to third-party sites (mass scraping, credential stuffing, fake\n    account creation, denial of service).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://rindler.ai/llms.txt\n  x-probed: https://rindler.ai\n"
source_yaml_url: https://artifacts.apis.io/rindler/ai-preferences/rindler-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Rindler's own page on 2026-11-10.
synthetic: false
tags:
- Company
- MCP
- AI Agents
- Browser Automation
- Structured Data
- Website to API
- Agent Tools
- Y Combinator
---
