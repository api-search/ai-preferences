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
    stance: allowed
    text: The Service uses AI to classify tickets, to draft replies for a person to send, and on paid plans to answer customers from your knowledge base when its confidence clears a level you set.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://canhelpto.com/llms.txt
    x-probed: https://canhelpto.com
  train_ai:
    stance: prohibited
    text: We do not use your data to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: canhelpto
provenance_date: '2026-11-09'
provider_name: canhelpto
provider_slug: canhelpto-com
slug: canhelpto-com-ai-preferences
source_date: '2026-11-09'
source_filename: canhelpto-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://canhelpto.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: canhelpto\naid: canhelpto-com\nurl: https://canhelpto.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service uses AI to classify tickets, to draft replies for a person to send, and on paid plans to answer\n    customers from your knowledge base when its confidence clears a level you set.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://canhelpto.com/llms.txt\n  x-probed: https://canhelpto.com\n"
source_yaml_url: https://artifacts.apis.io/canhelpto-com/ai-preferences/canhelpto-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from canhelpto's own page on 2026-11-09.
synthetic: false
tags:
- Customer Service
- AI Integration
- MCP Server
- Help Desk
- Automation
---
